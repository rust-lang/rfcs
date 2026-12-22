- Feature Name: `wasm_externref`
- Start Date: 2026-07-28
- RFC PR: (https://github.com/rust-lang/rfcs/pull/3987)
- Tracking Issue: (TBD)

## Summary
[summary]: #summary

Support a new `externref` lang item as an opaque, unforgeable reference to a WebAssembly host value. It lowers to the WebAssembly [externref](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/Value_types/externref) reference type in function signatures, following the same semantics of Clang's well-established (since Clang 15) `__externref_t`. It is a bare-position-only type, legal solely as the top-level type of the parameters and return values of `extern "C"` functions (including `extern "C-unwind"` and function pointer signature slots), and of local bindings. It cannot appear inside any other type - no references, aggregates, statics, or generic arguments, with this enforced at type-check time.

## Motivation
[motivation]: #motivation

### Background: WebAssembly and Reference Types

The WebAssembly (Wasm) stack machine defines an embeddable Harvard architecture computed over numeric values (`i32`, `i64`, `f32`, `f64`) and a linear memory of bytes. Rust supports this model directly with every Rust value held as some number of bytes, either on the Wasm stack or in linear memory.

To support efficient interaction with host-defined values in JavaScript and other embeddings, the [Reference Types](https://github.com/WebAssembly/reference-types) proposal was added as part of WebAssembly 2.0, now available in all major Wasm engines. An `externref` is an opaque reference to an object owned by the host, such as a JavaScript string, object or function. Its memory is managed by the host, and the module cannot inspect it, convert it to an integer, or store it in linear memory. It can only be held in a Wasm local, on the operand stack, in a global or in a table, and be passed to and returned from functions.

For example, the following module imports a host function returning a reference and a host function consuming one, and passes the reference from one to the other:

```wat
(module
  (import "env" "host_create" (func $host_create (result externref)))
  (import "env" "host_use" (func $host_use (param externref)))

  (func (export "run")
    (call $host_use (call $host_create)))
)
```

The reference never exists in linear memory. It flows from one call to the next as an opaque handle on the operand stack. This module cannot be produced by the Rust compiler today, since Rust has no type which lowers to `externref`.

### The problem for Rust

It is a fundamental requirement for WebAssembly embedded in JS environments to interoperate with foreign host and JavaScript references.

In order to achieve this, third-party WebAssembly toolchains are required to own the representation of these foreign JavaScript values. We can see the importance of this need with the growth of the wasm-bindgen project crates, of which the RFC author is a core maintainer.

_If Rust is to allow the embedding of WebAssembly into host environments like browsers, Node.js, Cloudflare Workers without relying on third-party Rust WebAssembly toolchains, then it must solve the FFI problem for `externref`._

In the Rust Wasm ecosystem today, toolchains face a number of hard limitations with regard to externref interoperability:

- **Third-party Wrappers are Required**: Without native support in Rust, a third-party wrapper technique must be used instead. Typically, this involves creating a WebAssembly table, inserting the `externref` into that table, then using a numeric index to represent all foreign objects (exposed as `JsValue` in wasm-bindgen). Projects like wasm-bindgen are forced to fill this for functionality that could be in core.
- **Interoperability is Harmed**: A consequence of third party wrappers being required is harming interoperability. Sharing any JS value between separate Rust crates requires a shared representation of the table. wasm-bindgen's `JsValue` does not interoperate with other custom table wrapping systems. This in turn makes specific toolchain foreign wrappers "viral" and results in toolchain silos for all `wasm-*` targets, harming the entire Rust Wasm ecosystem.
- **Performance**: All operations on foreign references require multiple table accesses or updates, resulting in a performance cost that adds up over hot paths. Explicit drops are needed for all values from the table instead of being able to rely on implicit handles.
- **Optimization**: Direct use of `externref` allows more advanced static analysis of Wasm code enabling more optimization opportunities both for optimizers and V8. Without this direct codegen all usages as indirect table references hinder these opportunities for optimization.

The RFC's implementation directly exposes LLVM's existing support with no further low-level changes.

The majority of the design is in making sense of the special properties of `externref` in dealing with its opaque behaviours. We do this by making most usages of it a compile error (including `size_of::<externref>()`).

**The primary use case is a very minimal one:** supporting the marshalling of `externref` from one foreign function call to another foreign function call, and that is it.

This simple design has the benefit that size hierarchy handling is fully elided since **all generic use is banned** - `fn pass<T: Sized>(foo: T) -> T { foo }` cannot monomorphize on `externref` since it fails as a generic argument during type checking according to this RFC.

Wrapper types like `JsValue` in wasm-bindgen and other libraries can be refactored on top of `externref`, enabling better interoperability and performance for the Rust Wasm ecosystem.

### Scope

The goal of this RFC is Reference Types interop with JavaScript and other host values, and not interop with WebAssembly GC. It covers passing `externref` values to and from host functions, including the JavaScript builtins which engines provide to WebAssembly as imports, such as [`wasm:js-string`](https://github.com/WebAssembly/js-string-builtins). The `externref` type is its own type hierarchy, which can represent GC types, but does not represent the types for WebAssembly GC struct and array types, reference casts and tests, or typed function references.

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

`externref` is an opaque handle to a foreign value owned by the host (for example, a JavaScript object, string, or function). You cannot inspect it, dereference it, or store it in memory - you can only receive it and immediately pass it along to hand it back to the host:

```rust
#![feature(wasm_externref)]
use core::arch::wasm32::externref;

#[link(wasm_import_module = "env")]
unsafe extern "C" {
    fn host_create() -> externref;
    fn host_use(v: externref);
}

pub fn run() {
    unsafe {
        let r = host_create(); // a live host reference in a local
        host_use(r);
        host_use(r);           // `externref` is `Copy`: the same reference again
    }
}
```

`externref` is `Copy`. A copy duplicates the reference, and not the host value which it refers to, and costs nothing at runtime.

Exported functions may use it, and the host calls them with values directly:

```rust
#[unsafe(no_mangle)]
pub extern "C" fn roundtrip(v: externref) -> externref {
    v // identity-preserved: on JS hosts, roundtrip(obj) === obj
}
```

`externref` is severely restricted, because WebAssembly reference types cannot exist in linear memory. It may only appear as:

- a parameter or return type of an `extern "C"` function, including `extern "C"` function pointers,
- the type of a local binding.

Everything else is a compile error:

```rust
struct Holder(externref); // ERROR: no aggregates
static GLOBAL: externref = ...; // ERROR: no statics
let r: &externref = &v; // ERROR: no references
let o: Option<externref> = ...; // ERROR: no generic arguments
let c: Option<fn(externref)> = ...; // ERROR: no generic arguments, at any depth
let a: [externref; 2] = ...; // ERROR: no arrays
let f = |x: externref| x; // ERROR: no closures
fn helper(v: externref) {} // ERROR: only `extern "C"` functions
```

These restrictions are what make the type zero-cost: values live only in Wasm locals and on the Wasm operand stack, where the host GC can trace them. There is no `Drop`.

To store references in structs, collections, or across calls, libraries build owned wrapper types over Wasm tables (the one place references may rest), allocating a slot per stored value. This RFC deliberately leaves such storage to libraries.

## Reference-level explanation
[reference-level-explanation]: #reference-level-explanation

### The type

`externref` is a lang item defined in `core::arch::wasm32`, available on all `wasm32` targets:

```rust
#[lang = "externref"]
#[non_exhaustive]
pub struct externref;

impl !Send for externref {}
impl !Sync for externref {}

impl Copy for externref {}
```

It is `Copy`, since a WebAssembly reference can be duplicated freely: a use of a local is a `local.get`. The type must also implement `Clone`, but `clone` can never be called and is thus uninstantiable - its usage is banned by the type checker since naming `Clone::clone` makes `externref` a generic argument, which the [position rules][position-rules] reject.

It has no other trait implementations, and none can be added outside `core`. It is `!Send`/`!Sync` (host references are not portable across threads/instances) and implements `Sized` uninstantiably, by not participating in generics.

### Position rules
[position-rules]: #position-rules

`externref` is a *bare* type: its values can be held in locals and passed between functions, and nothing else. It is well-formed only as:

1. the top-level type of a parameter or return type of an `extern "C"` or `extern "C-unwind"` function, whether defined or imported;
2. the top-level type of a parameter or return slot of an `extern "C" fn` or `extern "C-unwind" fn` pointer type;
3. the top-level type of a local binding (`let`), including mutable bindings;
4. Value of a block, `if`, `match` or `break` expression carried through control flow;
5. Identifier and wildcard patterns

It is rejected in all other positions. The central rule is that `externref` is never a generic argument. The rule applies at any depth, and to inferred and implicit arguments as well as written ones, such as the `Self` type of a trait method call or of a coercion to a trait object. Its purpose is that a type parameter can never stand for `externref`, and neither can an associated type or an `impl Trait` type.

A function type which mentions `externref` is restricted for the same reason, since generic code can recover the parameter and return types of a function type through the `Fn` traits. A function which takes or returns an `externref` can be called directly, coerced to a function pointer, and stored as a function pointer in a local, a field, an array or a `static`. It cannot be passed to a generic function, placed in an `Option` or a `Vec`, or used as the receiver of a trait method. A struct which holds such a function pointer is an ordinary type and can be used with generics, since generic code cannot name the types of its fields:

```rust
let f: extern "C" fn(externref) -> externref = roundtrip; // OK: a function pointer
let w = f(v);                                             // OK: called through the pointer

struct Callback(extern "C" fn(externref) -> externref);

let c: Option<Callback> = Some(Callback(f)); // OK: externref is not contained in a generic position
let o = Some(f);                             // ERROR: `fn(externref) -> externref` used as a generic argument
```

All of the rules are enforced when an item is type checked, and no error depends on how a generic item is instantiated. This follows from the generics rule: since no type parameter, associated type or `impl Trait` type can stand for a type which mentions `externref`, every use of an `externref` is visible in the body where it is written. There are no post-monomorphization errors. This mirrors Clang's Sema enforcement for `__externref_t`.

A value is discarded by going out of scope. There is no destructor to run, and `drop(v)` is rejected as a generic call.

The following table lists the rejected positions in further detail:

| Position | Reason |
|---|---|
| Parameter and return type of a function or `fn` pointer type with any non-C ABI, including the Rust ABI | `externref` exists to cross the boundary with the host, which is the C ABI, and the Rust ABI is unspecified and free to pass a value through memory |
| A reference or pointer to a value: `&externref`, `&mut externref`, `*const externref`, `*mut externref`, and a by-value binding in a `match` arm which has a guard | a value has no address, and the binding is borrowed while the guard is evaluated |
| A value held in or passed through memory: an element or field of an array, slice, struct, enum, union or tuple, a `static` or `const` item, a closure capture, a variadic argument, a value live across a suspension point of an `async` block or other coroutine, and any parameter or return type of an `async fn` | a value has no byte layout. Captures are fields of the closure, and a coroutine stores its live values and its output |
| A generic argument: `Option<externref>`, `Vec<externref>`, and `T = externref` for any `fn f<T>` or `impl Trait` parameter, as well as `size_of`, `align_of`, `transmute`, `drop` and `mem::forget` | generic code may take references to, store and measure any `T` |
| A type through which generic code can name `externref`: a function type which mentions it, as a generic argument or passed to a generic function, closure parameters and return types, trait implementations for `externref`, an associated type, and the hidden type of an `impl Trait` | generic code can recover the parameter and return types of a function type through the `Fn` traits, and the type itself through a trait |

### Operational semantics
[operational-semantics]: #operational-semantics

Rust's Abstract Machine represents every value as a list of abstract bytes and every place as a location in byte-addressed memory. `externref` has no byte representation, so it cannot be described by the Abstract Machine as it stands, and this RFC requires extending it as follows.

**Values.** There is a new kind of value, `Externref`, which is an opaque identifier for a reference handed out by the host. The machine records which identifiers the host has created, and a value is valid only if it is one of them. A value has no further structure - it cannot be written as a constant, and the language has no operation which inspects or compares it.

**No byte representation.** The representation relation between values and lists of bytes is left undefined for `externref`. Everything which would need it is statically invalid, meaning that no such program exists in the Abstract Machine, rather than undefined behaviour: transmutes to or from `externref`, size and alignment queries, pointers and references to it, and `externref` as a field of a tuple, struct, union or enum or as an element of an array. Each of these is also excluded by the position rules above, which are how the surface language guarantees that only valid programs are produced.

**Locals.** In the Abstract Machine every local is a place, which is a location in memory. A local of type `externref` is not. Its value is held in the stack frame of its function, outside of memory, where it is either uninitialized or holds one `externref` value. It is created and removed there at the points where the storage of any other local is allocated and freed (`StorageLive` and `StorageDead` in MIR). Since such a local is not a place, no place expression can name it, and it follows that it has no address, cannot be borrowed, and cannot be read or written through a pointer. Memory itself is unchanged - there is no new address space, and no allocation ever holds an `externref`.

**Evaluation.** A value moves in four ways only: a local is read, a local is written, an argument is copied into a local of the callee's new stack frame when a function is called, and a return value is copied into a local of the caller when the function returns. None of these is a load or a store. Reading an uninitialized local is undefined behaviour, which cannot arise under this RFC since there is no way to obtain an uninitialized `externref`. Passing or returning an `externref` through memory is statically invalid, and so is passing or returning one in a call which does not use the C calling convention. A value only ever originates from the host, as the result of a foreign function or as an argument to an exported one, and comparing two values is likewise a call to the host.

**No interaction with the memory model.** Since a value never enters memory, the extension raises no aliasing, provenance or data race questions, and the memory model is unchanged.

**Relation to codegen.** A local of type `externref` in the Abstract Machine corresponds directly to a Wasm local or an entry on the operand stack, each of which holds one reference outside of linear memory. For other types, an implementation is free to keep a local in a register when its address is never observed. For `externref` there is no address to observe, so no such refinement is involved, and no table exists at runtime.

With this model, questions such as whether a MIR transform is correct, or whether MIR is correctly translated to LLVM IR, remain answerable for programs which use `externref`. A transform which moved an `externref` into byte memory would produce an invalid program.

These rules have been prototyped as a [draft extension](https://github.com/minirust/minirust/pull/325) of [MiniRust](https://github.com/minirust/minirust/), a model of the Abstract Machine, with tests under both its basic and Tree Borrows memory models. It builds on an [earlier draft by Hood Chatham](https://github.com/minirust/minirust/compare/master...hoodmane:minirust:externref), which also models pointers to an externref as indices in the externref table. This RFC does not adopt the externref pointer semantics, which only one form of the storage extensions described in [future possibilities][future-possibilities] would need.

### Codegen

`externref` requires the `reference-types` target feature, which is part of LLVM's default Wasm feature set (since LLVM 19), and which targets such as `wasm32v1-none` disable. A function which mentions `externref` in its signature or in its body must have `reference-types` enabled, either for the whole crate or by `#[target_feature(enable = "reference-types")]` on the function, and is otherwise rejected. As with the position rules, this is checked on each function as it is written, and not after monomorphization.

`externref` then lowers to the LLVM target extension type `target("wasm.externref")`. Target extension types are opaque to LLVM's memory model and cannot be stored to linear memory. The position rules guarantee no value ever requires such a home. Codegen must keep values in SSA form, including under full debuginfo (`dbg.value` only - debuginfo must not force a stack slot, which cannot be lowered for reference types). LLVM currently selects these functions via SelectionDAG only (GlobalISel is disabled for functions using reference types).

### FFI and ABI

`externref` is permitted only in signatures which use the C calling convention, where it is passed and returned directly as a single Wasm externref value, and never indirectly through memory. It is FFI-safe by construction. improper_ctypes treats it as a known-good type. Variadic positions are rejected (no memory representation).

Only the `"C"` and `"C-unwind"` ABIs are permitted. Other ABIs which lower in the same way on WebAssembly, such as `extern "system"`, are not, since nothing needs them. They can be permitted later without affecting any existing program.

## Rationale and alternatives

### Do nothing / rely on post-link rewriting

This represents today's status quo which wasm-bindgen's `externref` pass demonstrates, where its third-party toolchain is required to perform the whole-binary rewriting stage, unchecked by the compiler and unavailable to other toolchains. Where a language type is checked, composable, and toolchain-neutral, the third-party toolchain must own the host value system, and toolchains like wasm-bindgen remain a requirement for Rust embedding into WebAssembly.

### Asm-only trampolines (no lang type)

With `global_asm!`, externref-typed imports/exports and table shims can be authored entirely in assembly, with Rust seeing only slot indices. In prototype work along these lines we can verify this works, but the drawback is that every single binding function requires a custom trampoline, so we are back to the problem of needing a third-party bindgen system. The problem of removing the reliance on third-party toolchains remains unsolved. This experimentation itself has been the strongest motivation for the lang item: the minimal shared primitive for further low-level work.

### A general "unaddressable types" mechanism first

Designing a reusable `!Addressable` framework is a large language effort, while this RFC's rules are self-contained and match a shipped precedent (Clang), while still allowing being compatible with such mechanisms subsuming these rules later.

### Define externref with a table-based index

We see this design as storage which is layered on top of this RFC, as a library or as one of the later extensions described in [future possibilities][future-possibilities], rather than as an alternative to it, for the following reasons:

- **It still needs a by-value type at the ABI.** The host and C pass a bare `externref`, so a table-based design has to give the programmer a way to distinguish between the integer index and the actual `externref` host value. Without this RFC that therefore requires a marker type, for which the compiler generates a conversion at each boundary: an import return allocates a slot, an export return frees one, and each parameter is loaded from or stored to a slot. That brings an ownership convention for those slots which the programmer has to follow, and position restrictions of its own on where the marker may appear. The `externref` of this RFC is the simplest model of the same thing. The by-value position is the value itself, and the conversions are two ordinary operations which the programmer calls, loading from a slot and storing to one.
- **It puts allocation back on the hot path.** Every value must first be entered into the table and explicitly freed. A missed free can leak a host object. The table and allocator model become part of the runtime model definition. Optimizations which can elide these table operations could be layered on such operations, but deoptimizations of these hot paths would still remain a risk. A bare `externref` is managed by the host's collector for exactly as long as it is live, and needs no table, allocator or runtime support. That holds by construction of the type, and does not depend on compiler optimizations.
- **The layering is the same in other toolchains.** Clang has the by-value `__externref_t`, and the proposal to add `__externref_t*` to Clang and LLVM builds table slots on top of it, where dereferencing the pointer yields the value (https://discourse.llvm.org/t/rfc-webassembly-externref-t-pointers-in-clang-and-llvm/91914). The table index is thus a layer over the value type defined here, and not a replacement for it.

While a table-based design can be specified without this RFC by using a marker type, this RFC adds the by-value half in its most direct and simple form.

## Performance
[performance]: #performance

The cost of the table approach was measured with wasm-bindgen's own microbenchmark suite. The suite's Rust source was compiled unchanged with wasm-bindgen, and the same functions were written with `externref` and compiled with the prototype of this RFC. Every variant makes the same calls into JavaScript.

| Benchmark, time per iteration | wasm-bindgen | `externref` | plain JS |
|---|---:|---:|---:|
| `count_node_types`, per node visited | 60.1 ns | 15.7 ns | 7.0 ns |
| `call_first_child_structural` | 12.3 ns | 4.1 ns | 0.3 ns |
| `call_first_child_final` | 45.6 ns | 37.4 ns | 0.3 ns |
| `call_foo_bar_structural` | 4.4 ns | 4.1 ns | 0.3 ns |

These medians are measured from the Cloudflare Workers workerd runtime, with Node.js giving the same picture. The suite is a microbenchmark written against fake DOM accessors without real work being performed on each call, and does not represent browser performance with a real DOM.

The difference is the cost of a table slot for each value which enters Rust: an allocation and a `table.set` when the value arrives, and a free when it is dropped. `call_foo_bar` only passes a borrowed handle out, which costs a single `table.get`, and shows almost no difference. `call_first_child` receives a new value on every call and pays about 8 ns for its slot. `count_node_types` walks a tree with three calls for each node and takes a slot for each node it visits, and here `externref` removes 84% of the overhead which wasm-bindgen adds over plain JavaScript. The WebAssembly which the prototype emits for the `externref` versions matches a hand-written module.

The cost is paid per value, so it matters for code which makes many cheap calls into the host, and not for code which makes a few expensive ones. A request handler which only constructs a response from a string differs by less than 5%, which is within the noise of the measurement.

## Drawbacks

The cost of this RFC is the extension of the Abstract Machine described in the [operational semantics][operational-semantics] section.

- An extension of the Abstract Machine. `externref` is the first type whose values have no byte representation, so the Abstract Machine needs a new kind of value and locals which are not places, as described in the [operational semantics][operational-semantics] section. Memory and the aliasing model are unchanged, but every part of the specification which assumes that a value is bytes or that a local is a place has to handle the new case, and interpreters built on that assumption, such as Miri and compile-time evaluation, would need the same extension to support it. The position rules keep the extension to its smallest form, but it remains a change of a kind which Rust has not made before.
- A type that opts out of the type system's assumptions. Rust pervasively assumes values are addressable and can appear in generic contexts. externref is the first type excluded from `&T`, aggregates, and generics entirely. These checks are a whole new surface area to guard, and they extend to function types which mention `externref`.
- Poor integration with the rest of the language. A function cannot return an `externref` inside a `Result` or `Option`, so failure has to be signalled another way, such as by a second host function which tests the result. It cannot be held across an `await`, compared with `==`, wrapped in a newtype or given methods, and a helper function which takes or returns one has to be declared `extern "C"`. WebAssembly itself has no equality test for `externref`, so comparison is a call to the host in any design. The result is a primitive for marshalling at the FFI boundary, and not a type to build APIs on directly. Ergonomic APIs are expected to come from wrapper types which hold a table slot, whether built as libraries or on the storage extensions described in [future possibilities][future-possibilities].
- Restricted usefulness without storage. The bare type alone supports only transient marshalling, while real applications always need wrappers backed by a table or a global. This requires `global_asm!` (asm_experimental_arch) or future first-class support for tables and globals. The counterargument, validated by the prototype is that it is the optimal primitive to build table semantics from.
- Ecosystem generics friction. `fn foo<T>(t: T)` cannot accept externref, and a function which takes or returns one cannot be passed as a callback or stored in an `Option` without a wrapper struct, which in turn cannot use the built-in derives. This is inherent (it is the point of the restriction), but users will encounter it.

## Prior art
[prior-art]: #prior-art

- Clang / LLVM `__externref_t` (since LLVM 15): Clang added this type following the [RFC for WebAssembly reference types in Clang](https://discourse.llvm.org/t/rfc-webassembly-reference-types-in-clang/66939), with the same restrictions as this RFC: a value cannot have its address taken, be measured with `sizeof`, or be a member of a struct or array. Emscripten supports it in `EM_JS` functions and in exports. We cite it as evidence that these position rules can be implemented and used in a language built on addressable memory, and not as the justification for them. The later [LLVM RFC for `__externref_t*`](https://discourse.llvm.org/t/rfc-webassembly-externref-t-pointers-in-clang-and-llvm/91914) reflects the experience that storage is also needed, and adds it as a layer over the value type instead of replacing it.
- wasm-bindgen externref mode: wasm-bindgen represents a JavaScript value in Rust as a `JsValue` holding an index. In its externref mode, a pass which runs after linking rewrites the signatures of the module's imports and exports to take `externref` directly, and inserts the table operations which convert between the reference and the index into the module. This shows that the by-value ABI is wanted in practice, and what it costs to provide without language support: a whole-module rewriting stage which the compiler cannot check and which other toolchains cannot share.
- Wasm-GC languages (MoonBit, Kotlin/Wasm): these compile to WebAssembly GC, where a reference can be a field of a GC-managed struct, so they expose host references as ordinary values and pass them directly in FFI signatures. Host APIs designed for them, such as the JavaScript string builtins, therefore take and return `externref` by value. A language compiled to linear memory has no equivalent of a GC struct field, which is why this RFC only supports passing the value.
- Earlier design work for Rust by Tim Neumann: an [overview of the problem and the implementation options](https://hackmd.io/@TimNN/SJh8MNiN6), and a [proposal to fit such values into the type system](https://hackmd.io/@TimNN/Hk1LO6iMJe) through `AbstractValue` and `AbstractCopy` traits based on the Sized hierarchy RFC.

## Unresolved questions
[unresolved-questions]: #unresolved-questions

- `core::arch::wasm32::externref` or another location for the type?
- The operational model needs review by the opsem team.
- Supporting async functions with liveness checks: `externref` locals that are dead before every suspension point never enter the coroutine state and are sound to permit. The rule is checked against the state which the compiler computes for each coroutine, which can be more conservative than liveness as it appears in the source.

## Future possibilities
[future-possibilities]: #future-possibilities

- Integration with [RFC 3729](https://github.com/rust-lang/rfcs/pull/3729): In future possibilities, it describes a `Value` trait extending the Sized hierarchy below `Pointee` (`Sized: SizeOfVal: Pointee: Value`), for use cases like Wasm's externref. Under this proposal, `externref` would no longer be uninstantiably `Sized` as implemented here, but `Value` only. This could then allow the type checking to be relaxed to support generic positions, with the default bounds excluding all invalid positions, including aggregate containment (`Option<T>`, collections), statics, `size_of` and reference/pointer formation via `Pointee`. It would require two prerequisites beyond that trait though: that a type which is not `Sized` can be passed, returned and held in a local by value, which today is limited to the unstable `unsized_fn_params` and `unsized_locals` features, and that `Copy` can be implemented without `Sized`.
- Storage in tables and globals: a reference can only be kept in a WebAssembly table or global, and this RFC leaves both to libraries. A table is reachable today through `global_asm!`, where it is declared in assembly together with small functions which load and store an `externref` by value, so that Rust sees only those functions, and a global can be handled in the same way. First-class support could take several forms: intrinsics in `core::arch::wasm32` for the table and global instructions, or a pointer type such as `externref_ptr`, a pointer to a slot in a shared externref table which can be stored in structs, collections and statics and used with generics. In C that pointer is `__externref_t*`, as proposed for Clang and LLVM in [this LLVM RFC](https://discourse.llvm.org/t/rfc-webassembly-externref-t-pointers-in-clang-and-llvm/91914). Each of these builds on the `externref` of this RFC, which is what is loaded from and stored to a slot, and what is passed by value at the `extern` ABI. The earlier MiniRust draft linked in the [operational semantics][operational-semantics] section gives candidate semantics for the pointer form, as pointers into a table address space.
- Imported globals: an `extern` static of type `externref` could lower to an imported immutable WebAssembly global, read with `global.get`. A global is not linear memory, so this fits the model of this RFC, and LLVM can already emit it. With the JS string builtins proposal, this gives a module its string constants without any call into the host. Reading the static would have to produce a new reference each time, which itself requires the `Copy` type.
- Null references: `externref::null()` and `is_null(self)`, lowering to the WebAssembly instructions `ref.null extern` and `ref.is_null`, as Clang provides with `__builtin_wasm_ref_null_extern` and `__builtin_wasm_ref_is_null_extern`. This RFC leaves them out so that the type is fully opaque: every value comes from the host, and every test on one is a call to the host.
- Non-nullable references: `externref` lowers to the nullable WebAssembly `externref`. Builtins which return a non-nullable `(ref extern)`, such as `concat` and `substring` in `wasm:js-string`, are rejected by V8 unless the import declares exactly that result type, so they cannot be imported with the type in this RFC alone. Once LLVM can emit `(ref extern)` in signatures, this could be supported without a second type, via an attribute or otherwise, by marking a parameter or result as non-nullable in the WebAssembly signature while the Rust type remains `externref`.
- Transparent wrappers: a `#[repr(transparent)]` struct whose only non-zero-sized field is an `externref` could be given the same position rules as `externref` itself. This would allow typed handles such as `struct JsString(externref)` with inherent methods, at no cost. It requires extending the operational model so that such a struct is held outside of memory as its field is, where any `externref` field is currently invalid.
- Guarded `match` arms: a by-value binding in a `match` arm which has a guard is rejected because of how guards are lowered today, where the binding is borrowed while the guard is evaluated, and not for a reason inherent to the type. A change to that lowering could permit it. Since the only patterns for an `externref` are an identifier and a wildcard, the same code can always be written with an `if` inside the arm.
- Other reference types: `funcref` and the reference types of WebAssembly GC are also values with no byte representation, so the same position rules and operational model would apply to them. They are out of scope here.

The minimal proposal as presented here layers with each of the above outcomes both individually or in combination.
