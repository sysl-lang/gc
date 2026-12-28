# gc

A tracing garbage collector for sysl, over storage the caller supplies.

Reference counting cannot free a cycle, and `weak` only helps where the back-edge is known when it is
written. An interpreter running somebody else's program does not have that: a JavaScript closure
capturing the scope that holds it is a cycle nobody declared. So this traces.

```sysl
import sh.sysl.gc

// One block, from anywhere. A static array on a board, a malloc on a laptop.
var storage: [65536]u8 = [0u8; 65536]
var h = gc.heap(&storage[0], 65536, null)
```

The third argument is the heap's context: the client's own state, which a hook reads back with
`gc.context(h)`. `null` is fine for a client that keeps none. A heap that must grow past its first
block is given a hook that hands it more (see [Growing](#growing)).

**A heap local to a function is made over a `Buf[u8]`, not over an array or a `[]u8` of that function:**

```sysl
import sysl.buf.buf_filled

run_one(src: string) -> int
    var block = buf_filled(65536, 0u8)
    var h = gc.heap(&block[0], block.len(), null)
    ...
```

Over a local `[65536]u8` the first `gc.alloc(&h, …)` is refused, and from sysl 0.25.0 so is one over a
local `var block: []u8 = [0u8; 65536]`: *this value holds a raw pointer into an array literal and is
passed to 'alloc', which holds on to it, so it would outlive the frame*. That is sysl's lifetime rule
working as written. A heap hands itself to its hooks, and a `Grow` or `Roots` hook may keep what it reads
there; and once a heap has blocks from elsewhere, a sweep links the free storage of all of them, so a
module's block is left holding addresses in the function's.

**Over a `Buf` the lifetime is yours to keep**, as it is for any raw pointer into one. The buffer must not
grow while the heap is used, and nothing that points into it may be used after the function returns:
not a root, not an object, and not a block added to the heap from longer-lived storage. Where any of
those lasts longer, make the heap's storage last too. Module storage does, and is what a board uses.

## What a client writes

A `Kind` per object kind, a function that greys the roots, and calls to `alloc`.

```sysl
struct Obj
    tag: int
    props: [4]*u8

trace_obj(p: *u8, h: *gc.Heap)
    val o: *Obj = ptr_cast(p)
    for i in 0..<4
        gc.mark(h, o.props[i])

var obj_kind: gc.Kind = gc.Kind(&trace_obj)

new_obj(h: *gc.Heap, tag: int) -> *Obj
    var o: *Obj = ptr_cast(gc.alloc(h, sizeof(Obj), &obj_kind))
    o.tag = tag
    for i in 0..<4
        o.props[i] = null
    o
```

The collector never learns what `Obj` is. Every object points at the `Kind` its type shares, which is
the same type erasure sysl's own ARC uses to put a destructor behind a hook: one code path, no static
type, a heap that may hold anything.

**Payloads are 16-byte aligned whatever `base` is.** `heap` enters the block up to 15 bytes in, so
that the first payload lands on a 16-byte boundary, and every block after it is a multiple of the
16-byte grain. Up to 15 bytes of `cap` are given up to that. A block no bigger than the bytes given
up holds nothing, and every `alloc` on it answers `null`. A client may therefore keep a `u128`, a
SIMD vector or any 16-aligned type in a payload.

## What a collected object may hold

**Any sysl value.** A payload may hold a `&T`, a `&sync T`, a `string`, a `Buf`, a `Map`, or a
struct of them, beside the raw `*u8`s that point at other collected objects. Storing one takes a share
as any field store does, and **the sweep that frees the object lets go of it**, so a sysl-side value
lives exactly as long as its collected owner — a closure's compiled `&Lambda`, a string's bytes, a
vector's storage. The tracer still follows only collected objects; a counted field is never traced,
and needs no tracing, since the count keeps it.

The kind says how its payload is given back, with the `drop` hook and the payload's own type:

```sysl
struct Closure
    code: &Lambda          // counted: lives as long as the closure does
    name: string
    env: *u8               // a collected object: traced

trace_closure(p: *u8, h: *gc.Heap)
    val c: *Closure = ptr_cast(p)
    gc.mark(h, c.env)

var closure_kind: gc.Kind = gc.Kind(&trace_closure, drop = &gc.drop_as[Closure])

new_closure(h: *gc.Heap, code: &Lambda, env: *u8) -> *Closure
    gc.make(h, &closure_kind, Closure(code, code.name, env))
```

- **`gc.drop_as[T]`** is the drop glue of `T` as a hook: it moves the payload's value out and lets it
  go, releasing every counted field once. It runs after `finalize`, which therefore still sees the
  fields whole, in the sweep that frees the object and in `dispose`.
- **`gc.make(h, kind, v)`** allocates and moves `v` in whole, answering a `*T` (`null` on a full heap,
  where `v` is let go of instead). It writes the payload once, as `alloc_raw` does, and since the bytes
  it lands on hold no value, the store releases nothing. A `T` aligned to more than 16 bytes traps.
- **`alloc` and field-by-field assignment work too.** `alloc` zeroes the payload, and an all-zero
  counted field names nothing: its first assignment releases nothing, and `drop_as` lets go of a field
  never assigned without touching it. `is_null(o.code)` asks whether one has been.

**The zeroing is what makes assignment safe.** Assigning a counted value in sysl *releases the
previous occupant*, so the first write into a payload releases whatever bytes were already there — a
dead object's on a reused block, the allocator's leavings on a `malloc`ed heap. On anything but zero
bytes that release walks garbage, and the process takes a bus error later, a long way from the
assignment. So a payload that holds counted values comes from `alloc` (zeroed) or `make` (moved in);
an `alloc_raw` payload's counted fields are placed with `slot_put` or written as raw bytes, never
assigned.

**Release a `Buf` or a `Map` with `.release()`, never by writing an empty one.** A `Buf` and a `Map`
are references to a core, so `x = buf()` or `x = map()` releases the old core and then *allocates* a
new, empty one into the payload. Under a kind with `drop_as` that one is let go of at the sweep, so it
costs an allocation and nothing worse; under a kind without, nothing ever releases it. `x.release()`
gives the core back and leaves nothing behind.

**A kind with no `drop` lets go of nothing**, and a finalizer may release fields itself as before. A
counted field in an object whose kind neither drops nor finalizes it is held for ever.

## `alloc_raw`, for a constructor that writes every byte anyway

`alloc` zeroes the payload and a client's constructor then overwrites it, which is the same bytes
written twice: in an interpreter's profile `memset` plus `__bzero` was 1.87% of the whole run, and the
object constructor did not appear under its own name at all — the zeroing *is* what a construction
costs outside `alloc`. So:

```sysl
var o: *Obj = ptr_cast(gc.alloc_raw(h, sizeof(Obj), &obj_kind))
o.tag = tag
for i in 0..<4
    o.props[i] = null        // every byte, before the next allocation
```

Everything `alloc` does, `alloc_raw` does — the class, the split, the accounting,
`null` on a full heap — except clearing the bytes. **What the caller takes on in exchange is two
things, and the first is not the obvious one:**

- **Every byte of the payload is written before the next allocation and before the next collection.**
  The collector is a reader of this object that the caller does not schedule: the moment a collection
  starts, the object's `trace` runs over whatever is in the payload, and a half-written payload is a
  tracer following something that is not a pointer. "I will fill the rest in shortly" is not safe
  here in the way it would be with a single-threaded reader.
- **No reference-counted member may be assigned into it first**, for the reason the section above
  gives: the assignment releases the previous occupant, and the previous occupant is garbage. Such a
  member is *placed* — `slot_put(p, v)` moves a whole value into the payload releasing nothing — or
  written as raw bytes, or the object comes from `alloc`.

**`gc.make` is `alloc_raw` and a `slot_put` in one call**, typed, so a constructor holding counted
values gets the single write without spelling either: `gc.make(h, &kind, Obj(tag, …))`. A tracer
never sees the payload half-built, since nothing can collect between the two.

**`alloc` is the right entry point unless a measurement says otherwise.** The win exists only where
the caller was going to write the whole payload regardless — an interpreter's object constructor,
and not much else. On this package's own allocate-and-drop benchmark, with the payload constructed
in both arms so that the comparison is honest, `alloc_raw` is **6.4%** faster than `alloc`; a
benchmark that allocates and never writes makes it look like 30%, and that number is not about
anything real.

## The five hooks

`Kind` carries five, of which only the first is required; the rest default to `null`, so
`gc.Kind(&trace)` is the ordinary case and `gc.Kind(&trace, drop = &gc.drop_as[T])` the one for a
payload holding counted values.

| hook | when it runs | what it is for |
|---|---|---|
| `trace` | during marking | grey what this object references |
| `finalize` | during the sweep that frees it | release what it owns outside the heap |
| `weaken` | after marking, before the sweep | clear slots whose targets did not survive |
| `ephemeron` | between marking passes | mark the values whose keys turned out live |
| `drop` | during the sweep that frees it, after `finalize` | let go of the payload's counted values (`drop_as[T]`) |

Every hook is handed the payload and the heap: `trace` and `weaken` as `(*u8, @lets_out *Heap) -> unit`,
`finalize` and `drop` as `(*u8, *Heap) -> unit`, `ephemeron` as `(*u8, @lets_out *Heap) -> bool`. The mark
is there because `mark` and `is_live` link objects into the heap's own lists. `drop` runs under
`finalize`'s rules.

**`finalize` is handed the heap so that it can reach `context(h)`**, which is how a runtime's
finalizer gives a handle back to the runtime without a global. That is all the heap is for there: a
finalizer runs while the sweep is walking the block, so it may not allocate, may not mark and may not
resurrect what it is finalizing.

**`weaken` is what a `WeakRef` is.** An object whose `trace` does not mark its target, plus a `weaken`
that nulls the target once marking has decided the target is dead. It runs before anything is freed,
so a weak slot is never read after its target's storage has gone.

**`ephemeron` is what stops a weak map leaking, and its absence is silent.** A weak map holding
`key -> value` where the value refers back to its key is the ordinary shape — `wm.set(node, {owner:
node})` — and a collector that marks values strongly keeps that pair alive for as long as the map
lives, which is the exact leak a weak map exists to prevent. Marking them weakly is worse: a value
nothing else holds would be freed while its key is still in use. The answer is neither — a value is
marked *because* its key was marked, so marking must run again afterwards, since that value may be
some other entry's key. `collect` loops the hook and the worklist until a pass changes nothing.

**Each of those two passes runs only where a live object's kind has its hook.** Both walk the whole
heap in address order, live and dead, and for a program holding no weak value they would find nothing
on every object of every collection. The heap counts the live objects whose kind carries a `weaken`
and those carrying an `ephemeron` — raised as an object is handed out, lowered as the sweep frees
one, zeroed by `dispose` — and a pass whose count is zero is not run. `weak_objects`,
`ephemeron_objects` and `weak_walks` read the two counts and how many times a weak pass has walked
the heap, which is what the tests assert on.

**So a client that keeps a spare weak object alive for ever pays both passes for ever.** An
interpreter that reserves one of each kind for an out-of-memory path should take the reserve under a
kind without the hooks; in one interpreter benchmark the collector went from 58 ms to 40 ms once its
two reserves stopped counting.

**Finalizers and weak passes run in address order** within a block — the home block first, then each
added one, newest first — not in allocation order.

`dispose` finalizes and drops everything still live and empties the heap. Without it, a finalizer
that closes a file, or a counted field a `drop` would let go of, is never given back for anything
still reachable when the program stops.

## The context

```sysl
heap(base: *u8, cap: usize, ctx: *u8) -> Heap
context(h: *Heap) -> *u8
```

`ctx` is whatever the client's hooks need to find its own state — an interpreter's `Vm`, a runtime's
shared tables — and `context` hands it back with one load. **It is per heap, not per thread**: one
heap has one context whatever thread is running, there is no global and no thread-local, and there is
no setter, so the context is fixed when the heap is made. The collector never reads through it.

A client that already finds its state another way passes `null`. One that embeds the `Heap` in its own
state struct can recover that struct from `h` by subtracting the field's `offsetof`, which costs no
load at all.

## Growing

```sysl
type Grow = *extern(*Heap, usize) -> bool
grow_with(h: *Heap, hook: Grow)                     // null takes it away
add_block(h: *Heap, base: *u8, cap: usize) -> bool
block_overhead() -> usize
blocks(h: *Heap) -> usize
capacity(h: *Heap) -> usize
```

**A heap is a list of blocks, and the caller still supplies every one.** When `alloc`, `alloc_raw`,
`make` or `claim` finds no room in any block, it calls the heap's `Grow` hook with `least`, the fewest
bytes a block must have to serve that request, and tries once more. The hook hands over a block with
`add_block` and answers whether it did:

```sysl
var pool: [262144]u8 = [0u8; 262144]     // a board: pieces of a static pool
var pool_at: usize = 0

grow(h: *gc.Heap, least: usize) -> bool
    val n = max(least, 16384)
    if pool_at + n > pool.len then return false
    val ok = gc.add_block(h, &pool[pool_at], n)
    pool_at += n
    ok

gc.grow_with(&h, &grow)
```

A hosted client `malloc`s instead — usually twice what the heap already holds, `gc.capacity(&h)` —
and frees its blocks after `dispose`. **No hook, or a hook answering `false`, is today's `null`**, and
a heap that is never given a hook behaves exactly as a heap of one block always did.

- **Objects in every block are objects like any other.** `mark`, the weak passes, the sweep and
  `dispose` cover every block, an object may point into any block, and the bins are shared: a free
  block of any of them serves a request of its class. Each block is an arena of its own — a free run
  never spans two — and a request is served from free storage first, then from the untouched part of
  the home block, then of each added one, newest first, and only then from the hook.
- **`add_block` writes a record into the block's first bytes** (unlike `heap`, which touches nothing)
  and enters it up to 15 bytes in, so every payload stays 16-byte aligned. A block shorter than
  `block_overhead()` and one smallest object is refused with `false`; `block_overhead()` plus
  `block_length` of a request is what `least` is.
- **The hook runs inside the allocation**, under whatever lock the client holds for it, and must not
  collect: allocation never collects. Growth does not decide *when* to collect. A client scheduling
  collections by `live_size` (below) is unaffected; one that collected only when `alloc` answered
  `null` must refuse from the hook until it has collected, or it grows for ever.
- **An emptied block stays the heap's**, as one free block the next allocations reuse. With a release
  hook ([Giving pages back](#giving-pages-back)) its pages go back too: the block's `bump` falls to its
  start, and its share of `used` with it. A block is not unlinked and handed back to the client
  before `dispose`; the release hook is how an emptied block's memory returns.
- **What a block costs `mark`**: the home block's range test is inline, as before; a pointer outside
  it is tested against each added block in turn. Grow by a factor, not a constant, so that the count
  of blocks stays a logarithm of the heap.

## An object's kind, and a client's own descriptors

```sysl
const KIND_BACK: usize = 2 * sizeof(usize)
kind_of(p: *u8) -> *Kind
```

`kind_of(p)` answers the `*Kind` the object was allocated with, read from `p - KIND_BACK` in one load.
**`KIND_BACK` is frozen** — 16 bytes on a 64-bit target, 8 on a 32-bit one — so generated code may
load an object's kind inline without calling anything.

**The `Kind` layout is public: five pointer-sized hooks, `trace`, `finalize`, `weaken`, `ephemeron`,
`drop`, in that order** (0.5.0 appended `drop`). That is what lets a client begin its own per-type descriptor with a
`Kind` and extend it past the `Kind` as far as it likes — a variant tag, a field count, a name, a
table of offsets. It hands `alloc` the address of the descriptor, and `kind_of` gives the descriptor
back:

```sysl
struct Descriptor
    kind: gc.Kind          // offset 0
    tag: usize
    refs: usize

@assert(offsetof(Descriptor, kind) == 0, "a descriptor begins with its Kind")

trace(p: *u8, h: *gc.Heap)
    val d: *Descriptor = ptr_cast(gc.kind_of(p))
    ...

var p = gc.alloc(h, size, &d.kind)
```

One tracer then serves every type, reading what to trace from the descriptor, and a `match` on a
variant reads its tag through the same load.

## Pointers outside the arena, and constants a client builds

**`mark` ignores any pointer that is not into the arena's used part**: `null`, an address below the
arena, an address past what has been handed out, another heap's object. It reads nothing for one —
not even the two words before it — so a tracer may hand `mark` every field it holds without asking
which are heap objects. `is_live` answers `false` for `null` and **`true` for any other pointer
outside the arena**, because the collector does not own it and it never dies; a weak slot holding one
is never cleared.

The test is one subtraction and one compare: the header's offset from the arena's base, computed with
wrap, against the bump pointer. An address below the base, `null` among them, wraps to far above it.
The payload of a zero-byte object at the very top of the used part is the used part's end, and that
is in range.

**That is what lets a client keep constant objects outside the heap**, in its data segment, and mix
them freely with heap objects. The contract:

- **`kind_of(p)` is valid on any `p` whose `p - KIND_BACK` word holds a `*Kind`**, inside the arena
  or out. A client constant is laid out with a 16-byte prefix (8 on a 32-bit target) ahead of its
  payload: the `*Kind` (or a descriptor beginning with one), then a word the client leaves `0`.
- **The kind word is the only header word a client may forge.** For a `p` outside the arena, gc
  never reads that word or the word after it, and never writes anything there.
- `mark` and `is_live` take such a `p` as above: ignored, and live.

```sysl
struct Constant
    kind: *gc.Kind
    word: usize            // the collector's; left 0
    value: Box

var one: Constant = Constant(&box_descriptor.kind, 0, Box(1))
val p: *u8 = ptr_cast(&one.value)    // gc.kind_of(p) == &box_descriptor.kind; gc.mark(h, p) is a no-op
```

A pointer *into* the arena that is not an object's payload — into the middle of one, or at a freed
block — is still not a legal argument; the `checks` option traps on it.

## Checks

```hocon
gc { git = "github.com/sysl-lang/gc", version = "0.6.1", options = { checks = true } }
```

The `checks` option (default `false`) validates the heap as it runs and traps on the first fault:

- `alloc` / `alloc_raw` / `chunk_alloc` / `chunk_alloc_raw` with a `null` kind, or a kind whose
  `trace` is `null`;
- `claim` for more than `CHUNK_OBJECT_MAX` bytes;
- at `retire`: a chunk whose objects do not tile it from its start to where its thread stopped, or
  whose object, weak-object and ephemeron counts disagree with what is in it;
- `mark` / `is_live` of a pointer that is not the payload of a live object of this heap — a freed
  block, a pointer into the middle of a payload, a misaligned one;
- after every sweep and every `dispose`: the blocks tile the used part of the arena exactly, no two
  free blocks are neighbours, every free block is on the bin for its size and every bin holds only
  its own class, and the class mask agrees with the bins.

With checks on, **`foreign_marks(h)`** also counts the non-null pointers outside the arena `mark` has
been handed since the heap was made. It is a statistic, never a trap: a client with no constants
outside the heap expects it to read zero, and a client with some can see how many marks they cost.
With checks off it is not kept and reads zero.

**Off, it costs nothing.** Every guarded site is `if option_checks then …` over a constant, so at
`false` the code is not compiled at all. The traps are `trap()`, which needs no capability, so a
checked build still runs on a bare-metal target.

## Why it runs anywhere sysl runs

**The hard part of a portable collector is finding the roots, not marking them.** A conservative
collector — Boehm's is the one everybody reaches for — scans the machine stack, the registers and the
static data segment for anything shaped like a pointer. Every one of those is a per-target question
answered by a linker script and a register spill, which is why such a collector is a porting project
rather than a dependency.

This one never scans anything. The client hands over a function that greys its roots, because an
interpreter already knows where they are — its value stack, its scope chain, its globals. What is
left needs no operating system, no libc, no threads and no memory mapping: only a block of bytes.
That is why the manifest can state `requires {}` and mean it, and why there is no C in this package
to be missing a header on a freestanding target.

**This is a constraint on the client as well as a property of the collector.** Anything holding live
objects must be reachable from the root function — a coroutine suspended mid-`await`, a microtask
queue, a pending promise's reactions. In particular, **coroutines have to be heap-allocated frames
rather than native stacks**: a native stack per task is exactly the thing this collector will not
scan. That is the ordinary way to compile `async`/`await` anyway.

## Collect where you know what is live

**`alloc` never collects, and that is deliberate.** sysl has no stack maps, so an object reached only
from a sysl local is invisible to a mark phase that traces the client's roots. A collection triggered
from inside an allocation would sweep away the object its caller is halfway through building.

So a client collects at a point it chooses, where it knows what is live — the top of a statement
loop, or a bytecode dispatch boundary:

```sysl
roots(h: *gc.Heap)
    gc.mark(h, globals)
    for v in vm_stack
        gc.mark(h, v)

// ... at the dispatch boundary, not inside alloc:
if gc.live_size(&h) > threshold
    gc.collect(&h, &roots)
    threshold = max(Floor, gc.live_size(&h) * 2)
```

The cost of waiting is that peak memory runs higher than it strictly needs to. The benefit is that
the entire class of "the collector ran while I was holding a raw pointer in a local" cannot happen.

### Threshold on `live_size`, and grow it by what survived

**Both halves of those two lines matter.**

`live_size` is the bytes currently held; `used` is the high-water mark and *never falls*, because a
sweep returns storage to the free list rather than to the block. So `if gc.used(&h) > threshold`
asks **"has this heap ever grown past N"** — which is true forever once it is true. The client then
runs a full mark-sweep at every dispatch boundary for the rest of the program, reclaiming almost
nothing each time and reporting nothing wrong. slate found this the expensive way: a 20,000-iteration
loop ran **19,629 collections**, and the only symptom was that it was slow.

**A fixed threshold is the other half of the same mistake**, and it survives the first fix. Once a
program's genuine live set sits above the constant, every collection is immediately followed by
another. So raise the threshold to a multiple of what actually survived — the standard rule, and
what makes collection cost proportional to garbage produced rather than to statements executed.
A floor keeps it from thrashing on a small heap.

## Tracers live in a module, not in the entry file

**Hooks are reached by address, so every one must be a top-level function.** In an entry file — the
one with top-level statements — anything declared after the first statement is nested inside the
program's body, and a nested function has no address to take:

```
error: 'roots' is a nested function, so it has no address to take — what would have to travel
beside the address is the frame it reads, and a '*extern' is one word. A top-level function is
what has an address
```

The interpreter's state has to be reachable from the root function, and in an entry file that state
would be a local of the body — so the two requirements collide there and nowhere else. Put the object
kinds, the hooks, the roots and the state in a **module**, where a top-level `var` is module storage
and every function has an address, and let the entry file just drive it. Module storage states its
type, so a `Kind` is written `var obj_kind: gc.Kind = ...`.

## What it is, exactly

Mark and sweep. Stop the world, with the mark shared among as many threads as the client gives it.
Non-moving. Free lists segregated by size class, splitting, and
neighbours merged during the sweep. No generations and no write barrier.

**Non-moving is what makes it easy to use, and it is not a consolation prize.** An object never
changes address, so a client may hold a raw `*T` to a collected object anywhere — in a local, in a
struct, across a call — with no handle table and without telling the collector. A copying collector
buys locality and pays for it by making every one of those illegal.

**Every object costs a three-word header**: 24 bytes on a 64-bit target, 12 on a 32-bit one — one
link (a free block's bin link, or a marked object's worklist link; never both at once), the `*Kind`,
and one word holding the block's length with the mark and free flags in its low bits. A block is the
payload plus the header, rounded up to 16 bytes, so an 8-byte payload takes 32 bytes, a 16- or
24-byte payload 48 and a 32-byte payload 64. There is no list of every object: the passes that visit
them all — the weak passes, the sweep, `dispose` — walk the arena in address order. The header is
private apart from `KIND_BACK`: the kind and the length word are the last two words before the
payload in every layout.

**The mark phase is a loop, not a recursion.** A worklist threaded through the object headers means a
list a million long and a tree a million deep both cost O(1) stack. That is not an optimization: a
recursive mark phase is a stack overflow waiting for a client's data to get large enough, and it is
the one place where being simple and being correct come apart. `sysl test .` marks a 300,000-deep
chain to hold the line.

**A mark reads its object's header sixteen marks later, not at once.** On a heap larger than the
cache, the cost of marking is the cache miss on each header, and a mark that reads the header at once
waits out those misses one after another. So `mark` prefetches the header's line and parks it in a
sixteen-slot ring in the heap, and what it reads is the header parked sixteen marks earlier, whose
line has had that long to arrive. The ring is emptied whenever the worklist runs dry, before
`is_live` answers and by `dispose`, so no client can see the delay. It is a fixed 16 words of the
`Heap`, so the collector still uses no storage beyond the block it was given. `bench/mark` measures
it (`sysl build --release -O2 --lib ../.. .` there), marking 4,000,001 objects of an interpreter's
shape (records holding a string, a vector and its array) spread among garbage, best of ten
collections, three runs each, on an M-series Mac:

| marking order | without the ring | with it |
|---|---|---|
| shuffled: references unrelated to addresses | 141.6 ms, 35 ns an object | 45.6 ms, 11 ns |
| address order, as just allocated | 16.1 ms, 4 ns | 18.0 ms, 4.5 ns |
| 80,001 objects, all in cache | 206 µs | 228 µs |

**The shuffled row is the one a long-running program lives in**: once its objects have been
replaced a few times, what references what has nothing to do with where it sits, and every header
is a miss. Address order is the one case the hardware prefetcher already covers by itself, and there
the ring's bookkeeping costs about a tenth.

`gc.trace_calls(&h)` answers how many times a tracer has been called since the heap was made. Each
collection traces every object it reaches exactly once, so across a collection it rises by exactly
`live(&h)`.

## What an allocation costs

**A collector's sweep hands back tens of thousands of blocks at a stroke, so the free list is where a
tracing collector's allocator gets into trouble.** Searching one list for a block that fits makes an
allocation cost what the last collection freed — which is to say it gets slowest exactly when it has
just been given the most to work with. Against a heap holding 115,000 swept
blocks that costs **266 µs per allocation**, where the same allocations on a fresh heap cost 8 ms in
total.

So the free storage is segregated by size class:

- **Below a kilobyte, one bin per exact size**, sixteen bytes apart — the granularity every block is
  rounded to anyway. A bin holds blocks of one size, so its head either is the answer or the bin is
  empty: nothing is examined and rejected, and the common case is a single pointer read.
- **Above a kilobyte, one bin per power of two.** A bin like that spans a range, so at most eight of
  its blocks are examined; failing that, the head of any larger class serves, since every block there
  is bigger than anything the request's class could hold.
- **A block bigger than the request is split** and the remainder goes back on the list for its own
  class, so a freed 4 KB block does not vanish into a 32-byte object.
- **Neighbours that are free at the end of a sweep are merged into one block.** Nothing but an
  address-ordered pass can see that two blocks are adjacent, so the sweep IS that pass: it walks the
  block from its base to the bump pointer once, frees each unmarked object as it meets it, and
  closes every run of adjacent free blocks into its bin.
- **The sweep is one sequential read of each header**, in address order, with no object list to
  chase. Per dead object what is touched is its size, its mark, its kind's `finalize` (called only
  where it is not null), and the kind's two weak hooks only while a weak object is live at all.
- **"Which is the next class above this one that has a block" is a bit scan**, not a walk up the
  array. The heap carries two 64-bit words with a bit per class, set exactly when the class has a
  block, and the search is a shift and a `trailing_zeros`.
- **"Which class is this block" is a bit scan too**, `leading_zeros` rather than a shift loop. A heap
  in its steady state is one big free block, so an *ordinary small* allocation splits it and pushes
  the large remainder back, and the remainder is what the class computation runs on. The width of a
  `usize` comes from `sizeof`, not from `count_ones() + count_zeros()`: the second is two population
  counts of a *runtime* value, and arm64 has no scalar popcount.

  **That search is the steady state rather than the exception, which is why it is worth a word of
  storage.** A sweep coalesces neighbours into large blocks and a split hands remainders back to
  large classes, so a program allocating small objects finds its own class empty almost every time
  and starts climbing. Climbing 87 classes would mean 87 dependent loads per allocation.

A benchmark that sweeps 115,000 × 192-byte blocks, each separated from the next by a survivor so
that none of them can merge, then allocates 16,000 objects of a size that fits none of them, runs in
under 60 ms, including building the 230,000 objects and collecting over them. A single free list
searched linearly takes 21.9 s on it.

`gc.alloc_steps(&h)` answers how many free blocks the allocator has examined since the heap was made.
It exists so that this is a property a test can assert on rather than a wall-clock measurement: the
suite fills a heap, sweeps 100,000 blocks out of it, and requires that 10,000 following allocations
examine a bounded number of blocks between them. A client can read the same number to find out
whether its own workload is paying for a search.

## The costs, named

- **The sweep walks the whole block, not just the objects.** It costs a step per block, free ones
  included, which is the price of never fragmenting.
- **A large class is a range, so it is searched.** At most eight of its blocks are examined before
  the request is served out of a larger class instead, and the rest of that class is walked only
  when the heap is otherwise full and the answer would be `null`.
- **Stop the world.** Collection pauses for as long as the live set takes to trace.
- **The ephemeron pass is O(entries × passes).** It re-walks every live object with the hook until a
  pass changes nothing. Weak maps are usually few and small; a program with many large ones would
  feel it. A heap holding no live object with the hook skips the pass entirely.
- **A heap grows only through its hook.** Without one, `alloc` answers `null` when the block is
  full, and a caller that ignores that will write through it. With one, a `mark` of an object in an
  added block costs a range test per block ahead of it.
- **A `drop` is a call per dead object of its kind**, beside `finalize`'s; a kind without one pays a
  load and a compare.

Each of those is a thing to fix if it ever matters, and none of them is load-bearing on the
interface.

## Migrating from 0.5.x

- Nothing is required: a heap marks on one thread until it is given markers. The floor is sysl
  0.20.0.
- **A client that stops several threads to collect** may give the heap `mark_in_parallel` and have
  the stopped threads `assist` (see [Parallel marking](#parallel-marking)). Its tracers must then
  write nothing shared but what `mark` writes.
- The `Heap` grew by the markers' shared state: a few words and a pool of 32 segments.

## Migrating from 0.4.x

- Nothing is required: `gc.Kind(&t, f, w, e)` still builds the same kind, `heap` still makes a heap of
  one block, and a heap with no `Grow` hook behaves exactly as before. The floor is sysl 0.15.0.
- `gc.Kind(&t, null, null, null)` may be written `gc.Kind(&t)`.
- A client descriptor that begins with a `Kind` now finds its own fields one word later (`drop` was
  appended); it is rebuilt from source, so only hand-computed offsets need a look.
- **An index standing in for a `&T`** — the workaround 0.4 documented — may become the `&T` itself,
  under a kind with `drop = &gc.drop_as[T]`, built with `gc.make`.
- **A finalizer that only released counted fields** (`x.release()`, `x = ""`) may be replaced by
  `drop = &gc.drop_as[T]`.
- **A client that sized one block for its worst case** may start small and `grow_with` a hook.

## Migrating from 0.2.10

- Change `gc.heap(base, cap)` to `gc.heap(base, cap, null)`, or pass the client's state where its
  hooks want `gc.context(h)`.
- Change each finalizer `finalize_x(p: *u8)` to `finalize_x(p: *u8, h: *gc.Heap)`; one that has no
  use for the heap ignores it.
- Do not rely on finalizers running in allocation order; they run in address order.
- Drop a client-side range test guarding `mark`; `mark` ignores pointers outside the arena and
  `is_live` answers `true` for them (`false` for `null`).
- Size accounting by object: the header is 24 bytes on a 64-bit target (12 on a 32-bit one), so
  recompute any layout or capacity that assumed the old header.
- Optionally move a descriptor pointer kept in a payload's first word into a `Kind`-first descriptor
  and read it with `kind_of`, which saves the word in every object.

The block a consumer writes:

```hocon
dependencies {
  gc { git = "github.com/sysl-lang/gc", version = "0.6.1" }
}
```

## Threads

A heap is one piece of shared state: its context, its counters, and its bins. A
client that allocates from several threads serializes `alloc` with its own lock and stops the world
for `collect`, which runs on one thread — and marks on as many as it is given markers for (see
[Parallel marking](#parallel-marking)). The context is per heap, not per thread. Every counter —
`live`, `live_size`, `weak_objects`, `ephemeron_objects`, `alloc_steps` — is updated by the
allocation, the retire or the sweep that changes it, so each is exact whenever no `alloc`, `claim`
or `collect` is running **and no chunk is out**.

**Growth and counted fields change nothing above, and add two things to keep.** The `Grow` hook runs
inside `alloc` or `claim`, so under the lock those already take, and `add_block` is called under it
too; the block list is heap state like the bins. And a `drop` runs on the collecting thread: a counted
value stored in an object that another thread also holds is let go of there, so where objects cross
threads their counted fields are `&sync T` (or `&sync Frozen[T]`), whose counts are atomic. The
compiler cannot check that for a payload — it is written through a raw pointer — so it is the
client's rule, exactly as it would be for a C structure holding them.

### Chunks: allocation with no lock

With eight threads allocating, a lock around every `alloc` is the program. A **chunk** takes the
lock off the common path: a thread claims a run of the arena under the client's lock, then hands
out objects from it by bumping a pointer, touching nothing shared.

```sysl
struct Chunk                                              // one per thread, kept by the client
chunk() -> Chunk                                          // an empty one
const CHUNK_OBJECT_MAX: usize = 2048                      // the largest payload a chunk serves
claim(h: *Heap, c: *Chunk, size: usize) -> bool           // under the lock
chunk_alloc(c: *Chunk, size: usize, kind: *Kind) -> *u8   // no lock; zeroed
chunk_alloc_raw(c: *Chunk, size: usize, kind: *Kind) -> *u8
retire(h: *Heap, c: *Chunk)                               // under the lock, or world stopped
chunks_out(h: *Heap) -> usize
```

A thread's allocation:

```sysl
var p = gc.chunk_alloc(&t.chunk, size, kind)
if p == null
    if size > gc.CHUNK_OBJECT_MAX
        lock(); p = gc.alloc(h, size, kind); unlock()
    else
        lock()
        if !gc.claim(h, &t.chunk, size)
            unlock(); stop_world_and_collect()
            lock(); gc.claim(h, &t.chunk, size)
        unlock()
        p = gc.chunk_alloc(&t.chunk, size, kind)
```

and a collection:

```
stop the world
for each thread t: gc.retire(h, &t.chunk)
gc.collect(h, roots)
resume
```

- **`chunk_alloc` answers `null`** for an empty or spent chunk and for a `size` above
  `CHUNK_OBJECT_MAX`. It never touches the heap and takes no atomic: a compare, a bump, and the two
  header words. Every promise of `alloc` holds — the payload is zeroed (`chunk_alloc_raw` carries
  every caveat of `alloc_raw`), 16-byte aligned, and has the header `alloc` writes, so `kind_of`,
  `mark`, the weak passes, the sweep and `dispose` treat it like any other object. The client writes
  nothing in the header, which stays private.
- **`claim` retires whatever the chunk held, then carves a fresh one, reusing free space before the
  arena grows**: a free block of at least a whole chunk, cut to one; else any free block of at least
  8 KiB (or the chunk length where a small heap's is shorter), taken whole; else the longest free
  block that holds the object, taken whole; else one exactly the object's length, which its object
  fills to the end; and only then the part of the arena never handed out.
  The holes a sweep leaves between survivors are reused, so a heap in a steady state with a budget
  of what survived levels off at two and a half to three times what is live (two is the floor; the
  rest is holes too short for any object) rather than growing by a chunk at every claim. **`false` means no block holds it**:
  retire every chunk, collect, claim again; a second `false` is out of memory. A chunk is a
  sixty-fourth of the arena, held between 32 and 256 KiB and never longer than the arena.
- **Every chunk is retired before `collect` and before `dispose`, and a chunk still out traps
  there**, whatever the options: the tail of an unretired chunk is bytes no walk of the arena can
  read. Retire turns the unused tail into an ordinary free block and adds the chunk's object,
  weak-object and ephemeron counts to the heap's, in constant time. Threads retire at exit too.
- **`live_size` is charged a whole chunk at claim and refunded the tail at retire**, so while chunks
  are out it over-reports by at most their unused parts: a budget fires a little early, never late.
  `used` rises by a whole chunk carved from the untouched part.
- **Publication.** gc's stores into a chunk object's header are plain. A client that publishes
  objects with a release fence after construction and stops the world through a sequentially
  consistent safepoint handshake — as avin does — has already ordered them before the collecting
  thread reads them; gc asks nothing more.

A client that never claims pays nothing: `alloc`, `alloc_raw`, `mark` and the sweep carry no chunk
code on their paths.

### Parallel marking

On a large heap the mark is nearly all of a collection, and a client that stops eight threads to
collect should not mark on one of them while seven wait. A heap given **markers** shares its mark
among as many threads as join it:

```sysl
type Assist = *extern(@lets_out *Heap, usize) -> unit    // "bring up to n more threads to assist(h)"
struct Marker                                             // one per marking thread, kept by the client
marker() -> Marker
mark_in_parallel(h: *Heap, slots: *Marker, n: usize, hook: Assist)
assist(h: *Heap)                                          // join the mark running on h, if any
markers(h: *Heap) -> usize
markers_joined(h: *Heap) -> usize
marker_traces(m: *Marker) -> usize
marker_shares(m: *Marker) -> usize
const PARALLEL: bool
```

```sysl
var slots: [8]gc.Marker = [gc.marker(); 8]

wake_helpers(h: *gc.Heap, n: usize)     // the client's own parked threads each call gc.assist(&heap)
    generation.add(1u64)

gc.mark_in_parallel(&heap, &slots[0], 8, &wake_helpers)
```

and `collect` is called exactly as before. It greys the roots on the collecting thread, opens the
mark, calls the hook with `n - 1`, assists itself, and returns once every thread that joined has
left. Nothing else changes: roots, tracers, the weak passes, finalizers, `drop` and the sweep are as
they were, and the weak passes and the sweep still run on the collecting thread.

- **The hook may return at once or wait for its helpers.** A hook that signals parked threads and
  returns lets the collecting thread mark beside them; one that starts threads on a `scope` and joins
  them does the marking there. Either way `collect` waits for every marker that joined.
- **`assist` is safe to over-call.** It answers at once when no mark is open, when the mark has
  finished, when every slot is taken, and on a heap marking on one thread — so a helper that wakes
  late, or a client that calls it from more threads than it asked for, costs a lock and nothing
  more. It must be called while the world is stopped for that heap, and the world must not resume
  before every call has returned. A hook that hands the heap to another thread reaches it through
  the client's own storage, as a runtime's helpers already do; the `h` it is handed is borrowed.
- **A tracer may run on any marking thread, beside others.** It is handed that marker's copy of the
  heap and calls `mark` on it as before; `context` reads the same context. So a tracer may write
  nothing shared but what `mark` writes, which is what a tracer does anyway.
- **The markers spin while they wait for work**, so `n` should be at most the cores the collection
  can have: on a stopped world, the core count.
- **`n` below 2, a `null` hook or `null` slots** put the heap back to marking on one thread.
  `markers_joined` says how many threads joined the last parallel mark (zero on one thread), and
  `marker_traces` how many objects a marker traced in it, and `marker_shares` how many runs of
  grey objects it handed to idle markers.
- **Where threads do not exist it compiles away.** `PARALLEL` is `true` on AArch64, x86 and Linux or
  Android; elsewhere — a Cortex-M, a RISC-V microcontroller, wasm — `mark_in_parallel` changes
  nothing, `assist` answers at once, `mark` carries no extra test, and not one atomic instruction is
  compiled, so the package builds for every board it built for, a Cortex-M0+ with no atomics among
  them.

**How it works.** Each marker marks into its own copy of the heap: its own grey list, prefetch ring
and counters, and the same blocks, kinds and context, which marking only reads. The one thing markers
contend for is the mark bit, which a marker sets with an atomic or; whichever sees the bit go from
clear to set pushes the object, so no object is traced twice and none is lost. A marker holding the
only work — the pool empty, every other marker idle — sets it with a plain store instead, since
nobody else can be marking until it hands work over. Work moves through a pool of segments: while
another marker is idle and the pool is empty, a marker hands over half its list (at most 256) once
the objects it holds times the objects it has traced since it last shared or took work reach 16,384,
and an idle marker takes a whole segment — each a constant number of stores under a spin lock. So a
marker that has just greyed a thousand children shares at once, a balanced tree shares every few
hundred objects, and a list, where a marker holds two or three, every eight thousand or so. Marking is
over when every marker inside is idle and the pool is empty, decided under that lock.

**A heap with nothing to share** — a list of lists, `List[List[int]]`, where each object leads to
the next — is marked by one marker at a time, and is a little slower with markers than without: the
parallel path's own bookkeeping per object costs about a tenth, and the rare hand-overs a little
more. Before 0.6.1 a marker handed over on almost every object there, and such a heap marked 3 to 14
times slower with 2 to 8 markers.

**What it costs**, from `bench/parallel` (`sysl build --release -O2 --lib ../.. .` there): a heap
shaped like a server's — 4,096 connections of requests, each request a record, a string, a vector
and its array of four leaves and a header array of four more — shuffled among garbage, best of ten
collections over three runs, on an 18-core M-series Mac (six performance cores) that other jobs were
loading. The helpers are a pool parked on a counter the hook bumps, as a runtime's stopped threads
are. "Collect" is the whole collection of a heap with no weak object, sweep included:

| markers | 25 MB, 483,329 objects: mark | collect | 100 MB, 1,921,025 objects: mark | collect |
|---|---|---|---|---|
| 1 | 3.0 ms | 4.4 ms | 12.9 ms | 20.0 ms |
| 2 | 2.0 ms | 3.7 ms | 7.9 ms | 13.4 ms |
| 4 | 2.2 ms | 2.9 ms | 4.8 ms | 11.5 ms |
| 8 | 1.5 ms | 2.7 ms | 3.1 ms | 8.8 ms |

The mark scales with markers once it is long enough to be worth waking them for: at 100 MB eight
markers mark four times as fast. At 25 MB a mark of 3 ms is close to what it takes a parked thread to
notice it is wanted, and on a loaded machine some helpers arrive after the end. What does not scale
is the sweep, which is now most of a large collection.

The same bench marks two more shapes, each about 100 MB: a list of 200,000 cells each holding a list
of ten (2,200,001 objects), and a balanced binary tree 21 levels deep (2,097,152). Best of ten mark
phases, all four builds run back to back in one job (load about 5 from other jobs):

| markers | list of lists, 0.6.0 | list of lists | tree, 0.6.0 | tree |
|---|---|---|---|---|
| 1 | 7.0 ms | 7.0 ms | 8.1 ms | 8.2 ms |
| 2 | 17.3 ms | 8.5 ms | 4.8 ms | 5.3 ms |
| 4 | 50.5 ms | 8.8 ms | 2.9 ms | 3.1 ms |
| 8 | 88.6 ms | 9.3 ms | 2.0 ms | 2.1 ms |

On one thread the mark is the 0.5 mark: `bench/mark` built against 0.5.0 and against this measures
the same (best of ten, three runs each: 4,000,001 shuffled objects 52.8–57.6 ms against 53.2–61.1 ms;
80,001 in cache 257–282 µs against 263–293 µs).

## Giving pages back

A sweep puts free runs back on the free lists, but without help the pages under them stay
resident. After a burst of allocation is dropped, the process keeps its peak footprint. A hosted
client can get those pages back by giving the heap a release hook:

```sysl
release(p: *u8, len: usize, h: *gc.Heap)
    mmap(p, len, PROT_READ | PROT_WRITE, MAP_FIXED | MAP_PRIVATE | MAP_ANON, -1, 0)

gc.release_pages(&h, &release, 16384)
```

**The host wires the hook to the OS, and gc itself makes no system call.** On macOS arm64 (page
size 16384), re-map the range in place with an anonymous `mmap(p, len, PROT_READ|PROT_WRITE,
MAP_FIXED|MAP_PRIVATE|MAP_ANON, -1, 0)`; in avin's measurement that took resident memory from
1,047 MB to 11 MB. Neither `MADV_FREE` nor `MADV_FREE_REUSABLE` lowered it. `MADV_FREE_REUSABLE` is
also unsound here, because gc hands a released run out again without a `MADV_FREE_REUSE`. Pace the
hook: releasing on every sweep cost a churning program 1.2 s of extra system time.

- **The hook is `gc.Release`, `*extern(*u8, usize, *Heap) -> unit`.** It is handed whole pages of
  the size you pass. Pass the host's real page size (16 KiB on macOS arm64, 4 KiB on most others).
  `release_pages` answers `false`, and changes nothing, when that size is not a power of two of at
  least 16. Passing `null` removes the hook.
- **After each sweep, and at `dispose`, every free run of at least `gc.RELEASE_MIN` (64 KiB) is
  released.** That means each whole page past the run's header. The header and its free-list link
  stay where they were, so the run is still an ordinary free block, and an allocation from it
  works whether the hook left the pages zero, stale or anything else. `alloc` still zeroes;
  `alloc_raw` still hands out whatever is there.
- **When that run is the last one and reaches the top of the arena, the arena shrinks.** `used`
  falls to the start of the run, and every whole page from there up is released. The next
  allocation past the live data then comes from the bump region again.
- **A page is never released twice unless it was handed out or written in between.** A released
  run remembers that it was released, and a piece split off it keeps the mark. A run merged from
  released pieces releases only the pages the pieces had not already released. `released_bytes`
  counts every byte handed to the hook.
- **The hook runs inside `collect` or `dispose`.** So it runs with every chunk retired, under
  whatever lock the client takes for collecting, and it must not call back into the heap.
- **Every block of a grown heap is treated the same way**, each its own arena: a block every object
  of which died hands back every whole page it had handed out, and its `bump` falls to its start.

**A heap with no hook behaves exactly as it does without this feature.** A board has nothing to
release to, and the package still asks for no operating system: the `mmap` belongs to the client.

## Tests

```
sysl test .
sysl test . --option checks=true
SYSL_EXTRA_CFLAGS="-fsanitize=address -g" sysl test .
SYSL_EXTRA_CFLAGS="-fsanitize=thread -g" sysl test . --file parallel_tests.sysl
(cd leaks && SYSL_COUNT_ALLOCS=1 sysl run .)
(cd board && sysl build-c . --target thumb-freestanding-softfp)
```

`leaks/` builds a ring of 2,000 objects over twenty-odd grown blocks, each holding a `&T`, a run-time
`string` and a `Buf`, and checks that every counted allocation is given back: it reports nothing on
stderr. With `NO_DROP=1` the same ring under a kind with no `drop` reports 7,999 left live, which is
what shows the check can fail. `board/` is a heap that grows into pieces of a static pool, built for
a Cortex-M with no operating system and no allocator.

The growth and counted-field tests (`grow_tests.sysl`) are checked the same way: with the sweep
walking only the home block six of them fail; with the sweep's `drop` call removed, six counted-field
tests fail; with `dispose`'s removed and the mark's range test blind to added blocks, six more.

The suite runs both ways. With `checks` off the tests that exist to see a check trap say `skip`, so a
plain run reports what it did not exercise rather than passing them unearned; with it on they run,
and every other test runs with the heap validated after every sweep.

The ones that matter most are checked by falsification rather than by passing: with
the weak map's values marked strongly instead of through the ephemeron hook,
`ephemeron_dead_key_drops_entry` and `ephemeron_self_reference_is_collected` both fail, and
`alloc_does_not_walk_the_whole_free_list` fails against a single linear free list. A test that could not have failed is not evidence.

The five class-mask tests are checked the same way. `assert_mask_agrees` reads both
views of every class — the bit and the bin — and is run after each allocation, each sweep and each
split, so a maintenance site left out of any of the five places that assign a bin fails it; the
scan's own edges (the lowest class, the highest, and the boundary between the two words, where a
shift by a whole word width would be undefined) are driven directly rather than through a heap,
because no request can reach a 16-byte class or an 8 GB one.

The seven weak-pass-count tests are checked the same way: with both passes forced off,
ten tests fail, every weak-reference and weak-map test among them.

So are the header and the range test. With `mark` pushing an object whatever its mark bit says, the
traced-once tests fail (a self-cycle, a node with two parents, an ephemeron's re-mark); with the range
test reduced to a `null` check, the constant, the weak-reference-to-a-constant, the arena-edge and the
`foreign_marks` tests fail; and with the range measured from the payload rather than the header, the
arena's base is taken for an object. Each `checks` trap
test fails with the check it exercises removed, except the `null`-kind one: an allocation naming no
kind stops on the null load without the check too, and the check only moves the stop to before any
heap state has changed.

The chunk tests (`chunk_tests.sysl`) are checked the same way: with the reserve dropped ten of them
fail, with the weak counting dropped from `chunk_alloc` the weak-object test fails, and with the tail
left uncredited at `retire` six `live_size` assertions fail.

The release tests (`release_tests.sysl`) use a hook that records each range and scribbles over
every byte of it, which is harsher than any real hook. They cover 4 KiB and 16 KiB pages, an arena
off a page boundary, the threshold one grain either side, the header surviving, `bump` falling
(including to zero and at an arena end that is not on a page), a released run merging into the top,
reallocating with `alloc`, `alloc_raw` and a chunk, repeated sweeps, no hook, a hook that never fires
laying out the heap identically to none, refused page sizes, removing the hook, and `dispose`.

The mark tests (`mark_tests.sysl`) check every node of random graphs, chains, cycles and a 100,000-wide
fan-out against a reachability walk of their own, through `trace_calls`, `live` and a finalizer that
records each death by id. They are checked the same way: with the ring left unemptied when the
worklist runs dry, ten of the other eleven fail; with `is_live` not emptying it first, the ephemeron that
asks about its own mark fails; with `dispose` leaving it full, a mark parked before `dispose` keeps an
object allocated after it; and with the drain after an ephemeron pass that answered `false` dropped,
that pass's mark is still parked after the collection.

The parallel tests (`parallel_tests.sysl`) mark with 2, 4 and 8 markers, with helpers started on a
scope the hook joins and with helpers left running that join the collecting thread late, and check
every node against the same kind of reachability walk: random graphs collected twenty times over,
graphs smaller than the ring, more roots than the pool has segments, 64 hubs racing for 4,000 shared
leaves two hundred times over, a 300,000-deep chain no second marker can help with, one object
holding 200,000 others (which must end up traced by more than one marker), a wide tree, an empty
heap, helpers beyond the slots, counted fields dropped exactly when their owner dies, and the weak
pass after a parallel mark. They are checked the same way: with the mark bit set by a plain
read-modify-write instead of an atomic or, five fail — objects traced twice, and a counted-field
test whose grey list the double push corrupted; with the end declared without waiting for the pool,
eleven fail. ThreadSanitizer reports nothing on them.
