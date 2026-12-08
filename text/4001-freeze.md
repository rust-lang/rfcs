- Feature Name: `freeze`
- Start Date: 2026-08-19
- RFC PR: [rust-lang/rfcs#4001](https://github.com/rust-lang/rfcs/pull/4001)

## Summary
[summary]: #summary

Introduce an operation similar to the LLVM `freeze` instruction, which converts
uninitialized values into initialized but arbitrary values:

```rust
impl<T> MaybeUninit<T> {
    const fn frozen(self) -> MaybeUninit<T>;
}
```

## Motivation
[motivation]: #motivation

At the moment, it is not possible in Rust to observe bytes in uninitialized
memory without invoking Undefined Behavior (UB). The two most important places
where uninitialized memory appears in a Rust program are:

- In padding between fields in an aggregate type
- In buffers which are allocated but have not been initialized

On real hardware, loads from uninitialized memory return an arbitrary bit
pattern, but in the Abstract Machine that defines the formal semantics of Rust
programs, uninitialized memory is modeled as containing a special
"uninitialized" value, and it is UB to perform almost any operation with such
value. Even reading an uninitialized byte into a `u8` is UB, because Rust
integer types must contain initialized values.

(A better and more detailed explanation of the concept of undefined memory is
the [classic article "What The Hardware Does is not What Your Program
Does"][ralfj-uninit].)

[ralfj-uninit]: https://www.ralfj.de/blog/2019/07/14/uninit.html

However, it is sometimes useful to bypass this restriction and be able to read
values in uninitialized memory as arbitrary but defined values. This is often
referred to as "freezing" memory, and this RFC proposes to add such an operation
to the language.

### Use case 1: Dealing with padding

If an operation requires integer types, currently it cannot be provided on data that contains
padding. For instance, Rust only has atomic operations on integer types. It is therefore not
possible to implement something like `Atomic<(u8, u16)>` by using `Atomic<i32>` under the hood.
Similarly, it is not possible to debug-print the raw byte representation of some arbitrary type, as
there may be padding in unknown places.

With a "frozen" operation, all these things become possible as regular Rust crates.

### Use case 2: Out-of-bounds reads

LLVM's new [speculative load][spec-load] lets us perform large, efficient reads even if some of the
bytes being read are out-of-bounds. Those bytes will then have `undef` value. One can now perform
SIMD operations on a vector that was loaded this way, and simply ignore the out-of-bounds lanes at
the end. However, this is not possible in Rust: the `undef` value makes it impossible to turn the
value into a SIMD type.

With a "frozen" operation, such a conversion becomes possible, so one can perform regular SIMD
operations on such a speculatively loaded value.

[spec-load]: https://github.com/llvm/llvm-project/pull/179642

### Use case 3: safe access to C bitfields

Suppose that we have a C library that defines a struct with bitfields:

```c
typedef struct Order {
    int side: 1;
    int price: 13;
    int qty: 7;
} Order;

Order* alloc_order(int side, int price, int qty) {
    Order* o = (Order*)malloc(sizeof(Order));
    o->side = side;
    o->price = price;
    o->qty = qty;
    return o;
}
```

We can use this library from Rust as follows, using code similar to what
`bindgen` would generate:

```rust
#[repr(C, align(4))]
struct Order {
    bitfield: [u8; 3],
}

impl Order {
    fn qty(&self) -> i32 {
        ((self.bitfield[1] & 0xc0) >> 6) as i32 | ((self.bitfield[2] & 0x1f) << 2) as i32
    }
}

unsafe extern "C" {
    unsafe fn alloc_order(side: i32, price: i32, qty: i32) -> *mut Order;
}

fn main() {
    let order: *mut Order = unsafe { alloc_order(1, 1234, 56) };
    let qty = unsafe { &*order }.qty();
    assert_eq!(qty, 56);
}
```

The problem is, the C code in `alloc_order()` that initializes `Order` only
initializes the first 21 bits (bytes 0 and 1, and first 5 bits from byte 2).
This means that `Order::qty()` accesses a partially uninitialized byte
`self.bitfield[2]`.

In Rust semantics, a byte can never be partially initialized, and the machine
code for the C function `alloc_order()` will also always write byte 2 in full,
so we can consider this byte to be initialized both on the Rust level and on the
machine level.

However, on the LLVM IR level, values can be defined or undefined on the level
of individual bits, and if the program uses LTO, the LLVM IR from C and Rust
will be linked and optimized together, which will lead to undefined behavior on
the LLVM level.

#### Solution with `frozen`

Using `frozen()`, it is possible to implement the bitfields in a sound way:

```rust
#[repr(C, align(4))]
struct Order {
    bitfield: [MaybeUninit<u8>; 3],
}

impl Order {
    fn qty(&self) -> i32 {
        let byte_1 = unsafe { self.bitfield[1].frozen().assume_init() };
        let byte_2 = unsafe { self.bitfield[2].frozen().assume_init() };
        ((byte_1 & 0xc0) >> 6) as i32 | ((byte_2 & 0x1f) << 2) as i32
    }
}
```

### Use case 4: clever data structures

There exist data structures designed to work with uninitialized memory. For
example, [this sparse set][sparse] stores a set of up to _N_ integers in _O(N)_
memory, with a lookup algorithm that may read from uninitialized locations
within that memory. Algorithms like these assume that
uninitialized memory can contain an arbitrary value, but we currently can't implement
them in portable Rust, because uninitialized memory can't be read at all.

[sparse]: https://research.swtch.com/sparse

However, it might already be possible to implement some of these data structures
soundly by using inline assembly. For example, with the sparse set, the "story"
for the inline assembly can be that we check that an element is present by a
linear scan of the dense array, without accessing the sparse, possibly
uninitialized array.

## Detailed design
[detailed-design]: #detailed-design

The proposal is to add this function into the standard library:

```rust
impl<T> MaybeUninit<T> {
    const fn frozen(self) -> MaybeUninit<T>;
}
```

The `frozen()` function replaces all uninitialized bytes in `self` with arbitrary
(non-deterministically chosen) provenance-free initialized bytes, and it keeps initialized bytes
unchanged. The return value of `frozen` is also a `MaybeUninit<T>`, because even if all the bytes
are initialized, it does not mean that the bit pattern can be interpreted as a valid value of type
`T`.

In practice, the `MaybeUninit::frozen()` call will usually be immediately
followed by `MaybeUninit::assume_init()`, which will reinterpret the bytes as a
value of type `T`. For integers and floats this is always sound, because every
bit pattern is a valid value of these types.

Multiple calls of the `frozen()` function on copies of the same value may return different
values of the uninitialized bytes. This means that we can't use this function to
turn a slice of uninitialized memory `&[MaybeUninit<u8>]` into a slice of
initialized memory `&[u8]` without actually writing initialized values into the
memory.

If `T` contains any padding bytes, they are immediately turned into
uninitialized bytes when the `MaybeUninit<T>` is returned from `frozen()`.

### Implementation

The `frozen()` function will be implemented in terms of a `frozen()` intrinsic
added to the compiler:

```rust
fn frozen<T>(input: MaybeUninit<T>) -> MaybeUninit<T>;
```

This intrinsic will have to be implemented in each codegen backend separately.

#### LLVM

LLVM has a `freeze` instruction that we mostly just have to expose.
For small types, which are represented as a single LLVM scalar or a pair of
scalars, the `frozen()` intrinsic can be directly translated to an LLVM `freeze` instruction.

However, values of non-scalar types, such as `MaybeUninit<[u8; 1000]>` are not
represented as values in LLVM registers, but are stored in memory and passed as
pointers, even if they are passed by-value in Rust. To implement the `frozen()`
intrinsic for these types, we need an operation that reads bytes from the source
memory location, freezes them, and writes them into the target memory location.

This is very similar to the `memcpy` operation, for which LLVM has a dedicated
intrinsic, `llvm.memcpy`. The best long-term solution is to add a variant of
`llvm.memcpy` that freezes the copied values into LLVM. There are at least two
options:

1. Add a new intrinsic (`llvm.memcpy.freeze`?)
2. Add an additional `isfreeze` argument to the existing `llvm.memcpy`
   instrinsic.

On the hardware level, "freezing `memcpy`" works exactly the same as normal
`memcpy`, so it may make more sense to go with the second option.

However, until LLVM adds support for this intrinsic, the compiler can generate a
call to a function that performs the freezing copy.

#### Cranelift

Cranelift does not have any notion of undefined values in the IR registers; in
effect, all values loaded from memory are frozen. This means that the `frozen()`
intrinsic is an identity function: it translates to a no-op for types that are
represented as Cranelift scalars, and to a `memcpy` for types which are passed
in memory.

#### GCC

To be determined.

#### Const eval/Miri

The `frozen` intrinsic also needs to be implemented for constant evaluation
(consteval) and inside Miri.

In Miri, uninitialized bytes will be replaced by pseudo-random value, matching the treatment
of other non-deterministic operations.

During consteval, we have to ensure that when the same constant is evaluated from different crates,
we always obtain the same result. We can easily achieve this by picking some fixed value, such as
`0x00`, for previously uninitialized bytes. This matches the treatment of other non-deterministic
operations during consteval, such as the sign of the NaN returned from `0.0 / 0.0`.

## Drawbacks
[drawbacks]: #drawbacks

### Leaking secrets

> when considering the security of programs that do non-deterministic
> operations, you should assume the result to be either random or your secret
> key, depending on what is worse.
>
> -- [Ralf Jung][ralfj-saying]

[ralfj-saying]: https://github.com/rust-lang/rfcs/pull/3605#issuecomment-2050472692

The biggest disadvantage of adding the `frozen` operation is that **a pure Rust
program can leak a secret that was previously stored in the uninitialized memory
without triggering UB**.

It is of course already possible to leak secrets by reading uninitialized memory
by using `unsafe`. However, at the moment this either requires inline assembly
or FFI, or it triggers UB if done from `unsafe` Rust, and there is a strong
community norm against causing UB (at least in libraries), and powerful tools
for detecting it (Miri, Valgrind, ...).

Once the `frozen` operation is added to the language, sound Rust code can leak
contents of uninitialized memory without using inline assembly or FFI and
without triggering UB, so neither the norm against UB nor the tooling will
protect against it. This is especially insiduous, because any `frozen` in the
whole program can realistically leak any secret processed by the program.

It is tempting to find another way to systematically make it a bug to leak secrets, e.g. by
declaring such an operation to be Erroneous Behavior (EB). However, it is entirely unclear what such
a definition should look like: "leaking a secret" is not something that can be defined on the level
of the Rust Abstract Machine, at least not in its current form. Erroneous Behavior is still
something Miri should be able to detect, but Miri has no way to know when a secret has been leaked.

There has been a proposal in 2015 to [disallow reading from uninitialized
memory][rfc-no-uninit-read], even if it would not otherwise cause undefined
behavior. That RFC is in direct contradiction to this proposal.

[rfc-no-uninit-read]: https://github.com/rust-lang/rfcs/pull/837

However, that proposal has *not* been accepted. And inline assembly can already be used to leak
secrets: one can implement the signature `(x: MaybeUninit<u32>) -> u32` by passing `x` through a NOP
inline asm block, and specify this operation as returning an arbitrary non-deterministic value
(i.e., the input `x` is ignored by the specification). This does not violate any documented
principle for inline assembly; it does not even violate the [storytelling
principle][ralfj-inline-asm] that has been proposed as a rigorous way to document what inline
assembly can or cannot do.

It is therefore already not enough to rely on the non-UB convention of the
Rust ecosystem. Inline assembly in fact is [already documented][asm-freeze] to have freeze-like
behavior for non-input registers. Ultimately, leaking secrets is just one of many bugs that a sound
Rust program can have, and UB is arguably not the right tool to reduce the chance of such bugs
slipping into production. `frozen` is a power tool, dangerous to use when held incorrectly, but Rust
generally does not shy back from empowering users to use power tools. We do our best to aid people
in using them correctly, but we don't lock them away.

[asm-freeze]: https://doc.rust-lang.org/reference/inline-assembly.html#r-asm.rules.reg-not-input

In that spirit, the documentation of `frozen` should clearly describe the risk associated with this
operation. It should set down clear expectations for how downstream APIs should use `frozen`: either
the API ensures that no secrets actually get leaked, as the values chosen by `frozen` cannot be
observed from the outside, or it should have loud and clear warnings informing users of the API
about the risk of leaking secrets.

### False positives in Valgrind

The `frozen` operation does not compile to any machine code, so memory debuggers
like Valgrind won't see that an uninitialized value that the program loaded from
memory has been frozen, so they will report an error if the value is then used.
This may cause a large number of false positives in sound Rust programs.

It is possible to ask Valgrind to treat a range of memory as initialized by
using the [`VALGRIND_MAKE_MEM_DEFINED`][valgrind-mmd] client request; these
requests are encoded as a specific sequence of instructions which does nothing
on a real CPU, but which is recognized by Valgrind and handled as "magic". It
would be possible to include these instructions inside the `frozen()` function
if the standard library is compiled with a certain flag, however it is not clear
whether Rust should include support for Valgrind inside the standard library.

[valgrind-mmd]: https://valgrind.org/docs/manual/mc-manual.html#mc-manual.clientreqs

## Rationale and alternative designs
[rationale-and-alternative-designs]: #rationale-and-alternative-designs

The `frozen()` function proposed in this RFC has this shape:

```rust
fn frozen<T>(input: MaybeUninit<T>) -> MaybeUninit<T>;
```

In particular:
- the input is `MaybeUninit<T>`
- input is taken by value (moved), not by reference
- the output is `MaybeUninit<T>`
- the function is safe

In the following sections, each of these decisions is justified by comparing it
with alternative proposals.

### Safety

One might be tempted to make the operation `unsafe`, to indicate that it is dangerous.
However, `unsafe` is strictly reserved for operations that can cause undefined behavior.
And `frozen` on its own cannot cause UB. So ultimately, `frozen` should be safe for the
same reason that `MaybeUninit::uninit()` is safe, or that making a raw pointer is safe:
you can't actually do anything unsafe with it without unsafe code elsewhere in the program.

### Read + `frozen`

One alternative is to read the input from a reference or a pointer, instead of
taking the input by value:

```rust
fn frozen<T>(input: &MaybeUninit<T>) -> MaybeUninit<T>;
fn read_frozen<T>(ptr: *const T) -> T;
```

The first disadvantage is that `MaybeUninit<T>` is `Copy` only if `T` is also
`Copy`. If we introduce an operation `&MaybeUninit<T> -> MaybeUninit<T>`, it
means that `MaybeUninit<T>` would in effect be copyable without using `unsafe`,
even if `T: !Copy`, removing one guardrail provided by `MaybeUninit`.

The second disadvantage is that this forces the compiler to emit LLVM stores and
loads even for scalar types, which could otherwise be frozen as-is. This will
make it slightly harder for LLVM to optimize the code.

### Freeze into `T`

Instead of returning a `MaybeUninit<T>`, the `frozen()` function can return `T`.
This is only valid if any bit pattern that can be produced by the freezing forms
a valid value of `T`; this can be either enforced with a trait bound (like
[`AnyBitPattern`][trait-any-bit-pattern] from `bytemuck`) or by making the
`frozen()` function `unsafe` and placing the burden of proof on the caller:

```rust
fn frozen<T>(input: MaybeUninit<T>) -> T where T: AnyBitPattern;
unsafe fn frozen<T>(input: MaybeUninit<T>) -> T;
```

[trait-any-bit-pattern]: https://docs.rs/bytemuck/latest/bytemuck/trait.AnyBitPattern.html

The first disadvantage is that this is strictly less powerful than returning
`MaybeUninit<T>`, because there can be valid use cases when the caller might
want to freeze a `MaybeUninit<T>` even if this does not immediately produce a
valid `T`: for example, if `T` is a struct, and some fields need to be "fixed
up" after freezing to produce a valid `T`.

Another disadvantage of the `T: AnyBitPattern` approach is that the caller might
know that some bytes in the input are already initialized, so freezing the input
will produce a valid `T` even if `T: !AnyBitPattern`. For example, if `input` is
a `MaybeUninit<char>`, the caller may know that the upper 3 bytes are
initialized to zero and only the least significant byte is uninitialized, so the
frozen value is always between 0 and 255 and thus it is a valid `char`, even
though not every 32-bit pattern is a valid `char` (and thus `char:
!AnyBitPattern`).

### Freeze into bytes

It has also been proposed that the `frozen()` function can return an array of
bytes:

```rust
fn frozen<T>(input: MaybeUninit<T>) -> [u8; mem::size_of::<T>()];
```

The first disadvantage is that if the caller wants to work with `T` instead of
`[u8]`, they would need to convert the bytes back into `T`, which adds
additional complexity and may lead to worse generated code.

The second disadvantage is that using const expressions like
`mem::size_of::<T>()` in function signatures is [unstable and
incomplete][generic-const-exprs], so it is [not
possible][ralfj-should-not-be-used] to use it in the standard library at the
moment (let alone in the signature of an exported function).

[generic-const-exprs]: https://doc.rust-lang.org/beta/unstable-book/language-features/generic-const-exprs.html
[ralfj-should-not-be-used]: https://github.com/rust-lang/rfcs/pull/3605#discussion_r1553734874

The third disadvantage is that if `T` contains pointers or references, the
behavior of a roundtrip through `[u8]` is unclear. During consteval, this is simply UB.
At runtime, the semantics are [under discussion][ptr2int transmute].

[ptr2int transmute]: https://github.com/rust-lang/unsafe-code-guidelines/issues/286

### In-place freeze
[in-place-freeze]: #in-place-freeze

Finally, there have been many proposals for an in-place freeze operation, which
replaces any possibly uninitialized bytes in memory with arbitrary but
initialized values.

```rust
fn freeze<T>(input: &MaybeUninit<T>) -> &MaybeUninit<T>;
fn freeze<T>(input: &MaybeUninit<T>) -> &[u8];
fn freeze<T>(target: &MaybeUninit<T>);
fn freeze<T>(target: &mut MaybeUninit<T>);
fn freeze<T>(target: &mut [MaybeUninit<T>]);
fn freeze<T>(target: &mut [MaybeUninit<u8>]) -> &mut [u8];
```

The canonical motivation for this operation is [`Read::read()`][read-read],
which needs a slice of initialized bytes (`&mut [u8]`), even if it never reads
those bytes and immediately rewrites them with the bytes produced by the reader.

[read-read]: https://doc.rust-lang.org/std/io/trait.Read.html#tymethod.read

The problem with this approach is that, as we will show in the next sections,
replacing uninitialized bytes with initialized bytes in memory needs to actually
overwrite the memory, both on the level of the Rust and LLVM Abstract Machines,
and on the level of actual hardware.

#### Rust semantics

In the Rust Abstract Machine, the in-place freeze [has to be modelled as a
write][ralfj-writes] because it modifies the state of the machine. In
particular, `&[MaybeUninit<u8>]` is `Send + Sync`, so multiple threads could do
an in-place freeze on this slice, and both would have to observe exactly the
same result without any synchronization between them. This means that an
in-place freeze operation needs a `&mut` reference.

[ralfj-writes]: https://github.com/rust-lang/rfcs/pull/3605#discussion_r1556391605

#### LLVM semantics

LLVM does not expose any instruction or intrinsic for in-place freezing, so the
in-place freeze would need to overwrite each byte in memory with the frozen
value. Even if LLVM had an in-place freeze intrinsic, it would need to be
modelled as a write in the LLVM semantics, for the same reasons as in Rust.

#### Real hardware

Finally, the in-place freeze needs to translate to actual memory writes even on
the level of actual hardware. Memory modelled as `MaybeUninit<u8>` may be
"uninitialized" on the hardware level, returning arbitrary values for each read
of a memory location until that location is initialized by writing the first
value into it.

The most common example of this behavior is `MADV_FREE`, an operation performed
by the [`madvise()`][man-madvise] syscall on Linux. When a memory page is marked
with `MADV_FREE`, the kernel can reclaim it any time, until the userland process
writes into it again. From the point of view of the process, it appears as if
the page is replaced with all zeros at some point.

[man-madvise]: https://man7.org/linux/man-pages/man2/madvise.2.html

Applying `MADV_FREE` on memory used by a Rust data structure is unsafe and UB,
but some memory allocators (e.g. jemalloc) can return memory allocated from
pages with the `MADV_FREE` flag set. This memory is modeled as uninitialized in
Rust, so without the presence of in-place freeze, this is actually safe.

For this reason, to account for `MADV_FREE`-d memory, an in-place freeze on a
Linux system must always write at least one byte to every page in the frozen
range.

However, it would be unwise to assume that `MADV_FREE` is the only situation in
which uninitialized memory exists on the hardware level. It is likely that there
are other circumstances where this may arise: for example, by using
[`userfaultfd` in Linux][userfaultfd], with [mismatched memory attributes on
ARM][arm-mma], or when the program is running under a memory sanitizer like
Valgrind.

[userfaultfd]: https://docs.kernel.org/admin-guide/mm/userfaultfd.html
[arm-mma]: https://support.arm.com/documentation/ddi0487/mb/-Part-B-The-AArch64-Application-Level-Architecture/-Chapter-B2-The-AArch64-Application-Level-Memory-Model/-B2-11-Mismatched-memory-attributes

This means that a cautious and future-proof implementation of in-place freeze
should read and write back each byte to guarantee that the uninitialized memory
is properly initialized.

However, once the `frozen()` operation is added to the language, users will be
able to safely write in-place freeze that does not overwrite every byte in the
frozen range, if they can guarantee that a smaller number of writes is
sufficient to turn the memory into arbitrary but initialized state. For example,
on a Linux system, they may write inline assembly that reads and writes just a
single byte per page (to account for `MADV_FREE` and other page-level
mechanisms), and the ["story"][ralfj-inline-asm] of this inline assembly can be a loop that
reads, `freeze`-s and writes every byte in the range.

### Naming: `freeze` vs `frozen`
[freeze-vs-frozen]: #freeze-vs-frozen

The method name `MaybeUninit<T>::frozen()` was chosen because only the returned
value is frozen, not the receiver. This is consistent with the existing `zeroed` method.
It is, however, not consistent with the established LLVM name `freeze`.

We have in the past often diverged from LLVM names (e.g. `memset`, `memcpy`, `memmove` all have very
different names in Rust), so this RFC proposes to maximize for clarity, not for consistency with
LLVM.

### Can we just use a volatile read?

The compiler must translate volatile reads into actual memory loads. It cannot
elide or reorder them, because a volatile read may have external side effects
(like reading from a memory-mapped hardware device).

However, volatile reads that are inside a Rust allocation (memory accessible to
a Rust program) still need to [obey the same rules][read-volatile] as normal
reads. In particular, the read must still produce a properly initialized value:
reading a `u8` from uninitialized memory with a volatile read is UB, so a
volatile read cannot simulate a `frozen`.

[read-volatile]: https://doc.rust-lang.org/std/ptr/fn.read_volatile.html

### Can we just use FFI or inline assembly?

Similarly, it is not sound to use FFI (or inline assembly) to "hide" the fact
that memory might be uninitialized from the compiler, and implement the `frozen`
operation like this:

```c
// C
int not_really_frozen(int input) {
    return input;
}
```

```rust
// Rust
unsafe extern "C" {
    safe fn not_really_frozen(input: MaybeUninit<i32>) -> i32;
}
```

While the exact interaction of FFI with the Rust Abstract Machine is not yet
defined, the [current thinking][ralfj-inline-asm] is that a FFI call is sound
only if its behavior can be expressed as a "story", a Rust code that gives the
same observable behavior as the call.

[ralfj-inline-asm]: https://www.ralfj.de/blog/2026/03/13/inline-asm.html

Without the `frozen` operation, there is no valid story for the
`not_really_frozen()` function: the story could be that the function returns an
arbitrary initialized value, but then the Rust code could not assume any
relation between the input and output, even if the input happens to be
initialized.

### Freeze granularity

A Rust program can never produce a partially initialized byte: a byte is either
initialized, with a value between 0 and 255, or it is uninitialized. However, in
LLVM, initialization is tracked per bit: each bit of a byte type is either a 0,
1 or poison. Other languages compiled to LLVM IR have features that allow them
to initialize only some bits in a byte; one example is C bitfields (see [the use
case above][use-case-c-bitfields]). This means that a Rust program that is
compiled with LTO can observe partially uninitialized bytes, even if Rust can
never produce them.

For this reason, we should document that the `frozen()` function will be lowered
into the `freeze` instruction in LLVM, at least for scalar types, so that code
that interacts with C bitfields can use `frozen()` to preserve values of
initialized bits in partly uninitialized bytes. However, the documentation
should make it clear that this is not a stability promise. Rust currently does
not make any guarantees about the LLVM IR that the compiler produces.

## Prior art
[prior-art]: #prior-art

It seems that no other language (C++, Zig, ...) provides anything similar to the
`frozen` operation. There have been many discussions about exposing LLVM's `freeze`
operation to Rust:

- [RFC: Add `freeze` intrinsic and related library
  functions](https://github.com/rust-lang/rfcs/pull/3605)
- [IRLO: `freeze(MaybeUninit<T>) -> MaybeUninit<T>` for masked
  reads](https://internals.rust-lang.org/t/freeze-maybeuninit-t-maybeuninit-t-for-masked-reads/17188)
- [URLO: Is it possible to read uninitialized memory without invoking
  UB?](https://users.rust-lang.org/t/is-it-possible-to-read-uninitialized-memory-without-invoking-ub/63092)
- [IRLO: API to acquire arbitrarily initialized
  buffer?](https://internals.rust-lang.org/t/api-to-acquire-arbitrarily-initialized-buffer/13213)
- [IRLO: WHAT-IF: Reading uninit RAM was not
  UB](https://internals.rust-lang.org/t/what-if-reading-uninit-ram-was-not-ub/13231)

Other related discussions were:

- [RFC: Never allow reads from uninitialized memory in safe
  Rust](https://github.com/rust-lang/rfcs/pull/837): this is the exact opposite
  of this RFC, mandates that observing values of uninitialized memory is always
  UB. This RFC was not accepted.
- [Unsafe code guidelines: What are the values of a union
  type?](https://github.com/rust-lang/unsafe-code-guidelines/issues/438):
  discussion that ended in a team decision that unions have no validity
  invariants, which means that unions (and in particular `MaybeUninit<T>`) have
  no validity invariants and can be treated as a sequence of potentially
  uninitialized bits, possibly carrying provenance.
- [Zig proposal: Eliminate uninitialized
  memory](https://github.com/ziglang/zig/issues/7115): proposes to remove the
  concept of uninitialized memory from Zig.

## Unresolved questions
[unresolved-questions]: #unresolved-questions

- Are the security holes opened by `frozen()` worth the benefits?
- How to implement freezing `memcpy` to freeze non-scalar values?
- Should the Rust function that exposes the freeze operation be named `freeze()`
  or `frozen()`? (see also the [discussion above][freeze-vs-frozen])

## Future possibilities
[future-possibilities]: #future-possibilities

- Expose the freezing `memcpy` as a method that combines `frozen()` and
  `copy_from_slice()`:

    ```rust
    impl<T> [MaybeUninit<T>] {
        const fn frozen_copy_from_slice(&mut self, src: &[MaybeUninit<T>])
            where T: Copy
        {
            assert_eq!(self.len(), src.len());
            for i in 0..self.len() {
                self[i] = src[i].frozen();
            }
        }
    }
    ```

- Add an operation that combines the `frozen()` + `assume_init()` for types for
  which every bit pattern is valid:

    ```rust
    impl<T> MaybeUninit<T> {
        const fn frozen_init(self) -> T where T: AnyBitPattern {
            // SAFETY: this is safe because the `T: AnyBitPattern` ensures that
            // the result of `self.frozen()` is a valid `T`
            unsafe { self.frozen().assume_init() }
        }
    }
    ```

  However, this would require a new trait in the standard library, so this might
  better be placed into [`bytemuck`][crate-bytemuck]

  [crate-bytemuck]: https://docs.rs/bytemuck/latest/bytemuck/index.html

- Add an operation that combines a read (bitwise copy) and `frozen()`, similar
  to `MaybeUninit<T>::assume_init_read()`:

    ```rust
    impl<T> MaybeUninit<T> {
        const fn frozen_read(&self) -> MaybeUninit<T> {
            unsafe { (self as *const MaybeUninit<T>).read().frozen() }
        }
    }
    ```

  Note that similar to `MaybeUninit<T>::assume_init_read()`, this performs a
  bitwise copy even if `T` is not `Copy`.
