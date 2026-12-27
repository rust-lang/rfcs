- Feature Name: `partial_impl_blocks`
- Start Date: 2026-12-26
- RFC PR: [rust-lang/rfcs#0000](https://github.com/rust-lang/rfcs/pull/0000)
- Rust Issue: [rust-lang/rust#0000](https://github.com/rust-lang/rust/issues/0000)

## Summary
[summary]: #summary

This proposal introduces **partial impl blocks**, a language feature that allows splitting the implementation of a single `(Trait, Type)` pair across multiple `partial impl` blocks within the same crate and with equivalent impl headers. The compiler conceptually aggregates these partial blocks into a single **logical impl** prior to coherence checking and type checking. The goal of this feature is _organizational ergonomics_ — to improve maintainability and readability of large trait implementations — without altering Rust’s safety, coherence, or dispatch semantics.

## Motivation
[motivation]: #motivation

Large Rust codebases frequently encounter **monolithic `impl` blocks** when traits with many methods must be implemented. This is especially true in scenarios involving:

- Trait implementations with many associated items

- Macro-generated method implementations intermixed with handwritten code

- Feature-gated method sets (`#[cfg(...)]`)

- Domain separations within a trait (e.g., I/O vs. metrics vs. diagnostics)

The current idioms for addressing these concerns — splitting traits artificially, heavy use of macros, or large blocks with interspersed `cfg` — lead to:

- Reduced readability

- Higher mental load when navigating trait behavior

- Harder refactoring and reasoning about code

`cfg_select!`, stable since Rust 1.95, can be used inside an impl to group methods by configuration, which removes much of the `#[cfg]` repetition. The methods still have to be written inside that one impl, so it does not let them move to a separate module.

### Example: TextForge

[TextForge](https://github.com/redlintles/textforge) is a text-processing language in which every instruction is a type that implements one trait, [`InstructionMethods`](https://github.com/redlintles/textforge/blob/cd184333d6f78baa66a193e6b70747fa748ffcb7/src/tokens/mod.rs#L172). At the linked commit, 90 types implement it. Each impl mixes three kinds of methods, as in this abridged version of [`Rnw`](https://github.com/redlintles/textforge/blob/cd184333d6f78baa66a193e6b70747fa748ffcb7/src/tokens/transforms/rnw/mod.rs):

```rust
impl InstructionMethods for Rnw {
    // Same body in all 90 impls.
    fn supports_preparation(&self) -> bool { true }
    fn get_params(&self) -> &Vec<TextForgeParamTypes> { &self.params }

    // Returns a constant that identifies the instruction.
    fn get_string_repr(&self) -> &'static str { "rnw" }

    // Specific to this instruction.
    fn to_textforge_line(&self) -> Cow<'static, str> { /* … */ }
    fn transform<'a>(/* … */) -> Result<Cow<'a, str>, TextForgeError> { /* … */ }
    fn set_params(&mut self, /* … */) -> Result<(), TextForgeError> { /* … */ }

    // Only present with the `bytecode` feature.
    #[cfg(feature = "bytecode")]
    fn get_opcode(&self) -> u32 { 0x1f }
    #[cfg(feature = "bytecode")]
    fn to_bytecode(&self) -> Result<Vec<u8>, TextForgeError> { /* … */ }
}
```

With partial impl blocks, a derive could supply the repetitive methods, and the bytecode methods could live in their own module:

```rust
// Expands to a `partial impl InstructionMethods for Rnw` with
// `supports_preparation`, `get_params`, `get_string_repr` and, only with the
// `bytecode` feature, `get_opcode`.
#[derive(Instruction)]
#[instruction(name = "rnw", opcode = 0x1f)]
pub struct Rnw { /* … */ }

partial impl InstructionMethods for Rnw {
    fn to_textforge_line(&self) -> Cow<'static, str> { /* … */ }
    fn transform<'a>(/* … */) -> Result<Cow<'a, str>, TextForgeError> { /* … */ }
    fn set_params(&mut self, /* … */) -> Result<(), TextForgeError> { /* … */ }
}

// bytecode.rs, compiled only with the `bytecode` feature
partial impl InstructionMethods for Rnw {
    fn to_bytecode(&self) -> Result<Vec<u8>, TextForgeError> { /* … */ }
}
```

A macro invoked inside the impl, or an attribute macro applied to it, can already generate the repetitive methods. A derive cannot add methods to an existing impl, because it only emits new items next to the type. A derive is also the only one of the three that sees the definition of the type.

Macros are not a full substitute, for reasons of readability and versatility: they can be hard to debug, and they do not always offer the same capabilities. A partial impl block is ordinary code, and a single `#[cfg(...)]` on the block, or on the module that contains it, defines where all of its methods apply.

Splitting the trait into smaller ones was tried in TextForge, and it required workarounds to convert between types, because a function that expects one trait object does not accept a similar one. The bytecode methods used to be in a separate trait, declared as `BytecodeTokenMethods: TokenMethods`. The parser produced `Box<dyn TokenMethods>`, but writing bytecode needed `dyn BytecodeTokenMethods`. To convert between the two trait objects, the project wrote each instruction out as text and parsed it again. The traits were later [merged](https://github.com/redlintles/textforge/commit/c96add8b826527b1bf87e2d200042cfa400142f6), and the [conversion functions were removed](https://github.com/redlintles/textforge/commit/ea053b3e89a005ef456c2f5ceff8e19541f9bdbb).

Trait upcasting, stable since Rust 1.86, does not solve this case. It converts a `Box<dyn BytecodeTokenMethods>` to a `Box<dyn TokenMethods>`, but the conversion needed here goes the other way, from the supertrait to the subtrait, and has no built-in support. A conversion method on the supertrait would work, but it adds to the trait's API only to undo the split. More generally, splitting a trait changes its public API, and is not possible when the trait belongs to another crate. Partial impl blocks keep one trait and one trait object type, and only change where the methods are written.

They also allow related methods to be grouped. A normal impl requires all of its methods to be in the same block, while partial impl blocks let each group of related methods have its own.

### Combining with other language features

Partial impl blocks are useful mainly because of how they combine with features that Rust already has:

- **Inherent impls.** A type can already have several inherent impls, in different modules of its crate. Partial impl blocks give trait impls the same flexibility, with the same rule that two blocks cannot define the same item.
- **Derives and other macros.** A derive can generate the mechanical part of an impl from the type definition, while the rest stays handwritten.
- **Conditional compilation.** One `#[cfg(...)]` on a block, or on the module that contains it, applies to a whole group of methods.
- **Modules.** Related methods can be next to the helpers and imports that only they use.
- **Trait objects.** The trait stays whole, so a single `dyn Trait` gives access to every method, however the implementation is organized.

Partial impl blocks aim to address the maintenance costs described above by enabling natural decomposition of a trait’s implementation into multiple focused blocks that are conceptually composed before semantic analysis.

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

### What Are Partial Impl Blocks?

A partial impl block is a `partial impl Trait for Type` block with the same trait and type, and equivalent generic parameters and where-clauses, as other partial impl blocks in the same crate. The compiler treats all such partial impl blocks as contributors to a single **logical implementation**.

**Example — Splitting an impl**

```rust
partial impl ExampleMethods for Example {
    fn method_a(&self) { /* … */ }
    fn method_b(&self) { /* … */ }
}

partial impl ExampleMethods for Example {
    fn method_c(&self) { /* … */ }
    fn method_d(&self) { /* … */ }
    fn method_e(&self) { /* … */ }
}
```

Conceptually, these two blocks are treated as if they were written as one:
```rust
impl ExampleMethods for Example {
    fn method_a(&self) { /* … */ }
    fn method_b(&self) { /* … */ }
    fn method_c(&self) { /* … */ }
    fn method_d(&self) { /* … */ }
    fn method_e(&self) { /* … */ }
}
```

### Why This Helps

#### Separation of Concerns

- Different responsibility areas can live in separate files or modules (e.g., I/O vs. error handling).

- Macros can generate part of the trait implementation while developers implement the rest manually.

#### Cleaner Feature-gating

Instead of using pervasive `#[cfg]` within a single large impl, feature-specific method subsets can live in separate partial blocks:

```rust
trait ExampleMethods {
    fn common_method(&self);
    #[cfg(feature = "foo")]
    fn foo_specific(&self);
    #[cfg(feature = "bar")]
    fn bar_specific(&self);
}

partial impl ExampleMethods for Example {
    fn common_method(&self) { /* … */ }
}

#[cfg(feature = "foo")]
partial impl ExampleMethods for Example {
    fn foo_specific(&self) { /* … */ }
}

#[cfg(feature = "bar")]
partial impl ExampleMethods for Example {
    fn bar_specific(&self) { /* … */ }
}
```

The trait uses the same `#[cfg]` conditions. If it required `foo_specific` in every configuration, building without the `foo` feature would fail with the usual "not all trait items implemented" error.

### Error messages

If a required item is missing from every block, the error points at all of them:

```text
error[E0046]: not all trait items implemented, missing: `method_c`
  --> src/core_impl.rs:4:1
   |
4  | partial impl ExampleMethods for Example {
   | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ missing `method_c` in implementation
   |
note: this implementation is also made up of this block
  --> src/other_impl.rs:4:1
```

If only one of two blocks is marked `partial`, the existing error for conflicting implementations can suggest the keyword:

```text
error[E0119]: conflicting implementations of trait `ExampleMethods` for type `Example`
   |
   = help: to split one implementation into several blocks, mark every block as `partial impl`
```

### Tooling and UX

Tooling such as rust-analyzer and `rustdoc` can visualize these aggregated impls as a _single logical block_, allowing users to navigate as if it were written monolithically.

## Reference-level explanation
[reference-level-explanation]: #reference-level-explanation

### Aggregation Semantics

Partial impl blocks:

- Must be marked with the contextual keyword `partial`. Two unmarked impls of the same trait for the same type remain an error, as today, and so does mixing marked and unmarked blocks.

- Must have the same trait and type, and equivalent generic parameters and where-clauses, as defined below.

- Must exist within the same crate, in any module.

- Are collected after macro expansion and name resolution but before coherence and type checking.

- Are conceptually merged into one logical impl for downstream semantic phases.

### Generic and Where-Clause Considerations

The trait and the type together, as written in `partial impl X for Y` and including their generic arguments, identify the logical impl that a block belongs to. All blocks of one logical impl must also have equivalent generic parameters and where-clauses. Explicitly:

Valid aggregation:
```rust
partial impl<T> Trait for Type<T> where T: Clone { /* … */ }
partial impl<T> Trait for Type<T> where T: Clone { /* … */ }
```

Not allowed:

```rust
partial impl<T> Trait for Type<T> where T: Clone { /* … */ }
partial impl<T> Trait for Type<T> where T: Debug { /* … */ }
```

Different where-clauses indicate different implementation domains and cannot be merged.

#### When headers are equivalent

Headers are compared after paths and type aliases are resolved. The names of generic parameters and the order of bounds do not matter, so these two blocks aggregate:

```rust
partial impl<T: Clone + Debug> Trait for Type<T> { /* … */ }
partial impl<U> Trait for Type<U> where U: Debug + Clone { /* … */ }
```

The compiler does not try to prove that two different sets of bounds mean the same thing. Blocks whose headers overlap but are not equivalent are conflicting implementations, as today. Blocks for different types or different trait arguments, such as `From<u8>` and `From<u16>`, belong to different logical impls.

Generic parameters must be declared in the same order, so that they correspond by position. These two blocks are not equivalent:

```rust
partial impl<T, U> Trait for (T, U) { /* … */ }
partial impl<U, T> Trait for (T, U) { /* … */ }
```

Const arguments in the header must be literals or const parameters. Expressions such as `Type<{ SIZE + 1 }>`, where `SIZE` is a constant, are not accepted in a `partial impl` header, because each block would create its own constant and the compiler could not directly tell that they are equal. This could be relaxed later.

### Associated types and constants

Associated types and constants follow the same rules as methods: each is defined in at most one block, and every block can use it.

```rust
partial impl Iterator for Counter {
    type Item = u32;
}

partial impl Iterator for Counter {
    fn next(&mut self) -> Option<Self::Item> { /* … */ }
}
```

### Completeness

The logical impl, not each block, must provide every required item. Provided items that no block defines use the default from the trait. A logical impl may consist of a single `partial impl` block, because `#[cfg]` can remove the others.

### Unsafe traits

If the trait is unsafe, every block must be written `unsafe partial impl`, so that the obligation is visible wherever part of the implementation lives. If the trait is safe, `unsafe` is an error on any block, as it is today.

### Other modifiers

- `partial` cannot be combined with `default impl`, which already has its own meaning for incomplete impls.
- `partial` cannot be used on negative impls (`impl !Trait for Type`), which have no items to split.
- If the unstable `const` modifier for trait impls is used, it must be the same on every block of a logical impl.

### Scoping and privacy

Each block resolves names in the module where it is written, with that module's imports and privacy. Aggregation does not give a block access to private items that its own module could not use.

### Inherent impls

`partial impl Type { /* … */ }` is an error. Inherent impls can already be split into several blocks and do not need the keyword.

### Syntax

`partial` is a contextual keyword (a [weak keyword](https://doc.rust-lang.org/reference/keywords.html#weak-keywords) in the Reference, like `union`), recognized only before `impl`. The sequence `partial impl` is a syntax error in item position today, and `partial` remains usable as an identifier everywhere else.

### Conflict Detection

If two partial impl blocks of the same logical impl define the same item in the same build configuration, the compiler shall reject the program with a hard error. It never chooses one definition over the other:

```rust
partial impl ExampleMethods for Example {
    fn method_a(&self) { /* … */ }
}

partial impl ExampleMethods for Example {
    fn method_a(&self) { /* … */ } // error: `method_a` is defined more than once
}
```

This is the rule that already applies to duplicate definitions inside a single impl (E0201).

Conditional definitions (with `#[cfg]`) that never co-exist at compile time are acceptable.

### Interaction with existing language features

#### Macros

Macro expansions that emit partial impl blocks naturally contribute to the aggregation, allowing macro-based codegen and manual implementations to coexist.

#### Conditional Compilation

`#[cfg]` allows exclusive definitions of subsets of methods. As long as conflicting definitions do not co-exist in the same build configuration, they are permitted.

#### Generic Implementations

Partial impl blocks respect the existing generic and where-clause system; only blocks with equivalent headers participate in the same aggregation.

### Implementation strategy (non-normative)

This plan is based on the rustc source at commit [`087137a`](https://github.com/rust-lang/rust/tree/087137af9877bea8fb2762d1d50d3930e220acb5). It has not been prototyped.

rustc identifies each implementation by the `DefId` of one impl block. Each partial block can remain a separate impl internally, with one block chosen to represent the group:

1. A new query groups the `partial` blocks of the crate by header. The first block of each group is its representative.
2. [`trait_impls_of`](https://github.com/rust-lang/rust/blob/087137af9877bea8fb2762d1d50d3930e220acb5/compiler/rustc_middle/src/ty/trait_def.rs#L358), which lists the impls of a trait, returns only representatives. Coherence therefore never compares two blocks of the same group.
3. [`impl_item_implementor_ids`](https://github.com/rust-lang/rust/blob/087137af9877bea8fb2762d1d50d3930e220acb5/compiler/rustc_ty_utils/src/assoc.rs#L62), which maps trait items to the items that implement them, returns the items of every block when given the representative.
4. Each item still belongs to the block where it was written, and keeps the imports, privacy and generic parameter names of that block.

Specialization is a precedent for step 3: the compiler can already select one impl and find the method in another.

Merging the blocks earlier would not work. In the AST, it is not yet known whether two paths name the same type. In the HIR, each item is already tied to the generic parameters of its own block.

The work could be split into these steps:

1. Parse `partial impl` behind a feature gate, and reject it on inherent impls.
2. Group the blocks, and use the groups in the queries above.
3. Check signatures and `unsafe` for each block, but missing items (E0046) once for each group. Add a check for items repeated across blocks, because E0201 is reported during name resolution, which sees one block at a time.
4. Record the groups in crate metadata, so that dependent crates can find items from every block.
5. Update rustdoc, rust-analyzer, rustfmt and Clippy.

The main risk is a query cycle: listing the impls of a trait would depend on reading generics and where-clauses, while the trait solver depends on that list. Comparing headers without normalizing types or calling the trait solver should avoid it, which is one reason for the restrictions on equivalent headers. Code that reads items directly from one impl block, such as the handling of `Drop`, would also need to be reviewed.

By limiting the effect to **when and where impl blocks are merged**, the proposal preserves the existing compilation model while enabling greater source-level flexibility.

## Drawbacks
[drawbacks]: #drawbacks

### 1. Organizational Abuse

**Concern:** Unrestricted spreading of partial impl blocks could lead to harder-to-read code.

**Mitigation:**

Inherent impls can already be placed in any module of the crate, so this risk is not new. It is greater for trait impls, though: today, a method that does not appear in the impl is known to use the trait's default, and with partial impls the reader has to check the other blocks. The `partial` keyword signals this. An opt-in lint could also require all blocks of a logical impl to be in the same module.

- Encourage lints (e.g., `too_many_partial_impls`, `impls_not_cohesive`).

- Tools and style guides can define best practices.

- rustfmt, rust-analyzer, and IDE integrations can show the synthesized full impl for clarity.

### 2. Tooling Support Requirements

**Concern:** Error diagnostics and navigation may suffer without tool support.

**Mitigation:** Partial impl aggregation is conceptually similar to existing analysis passes (macro expanded grouping, trait lookup). Tooling APIs already surface semantics that can be repurposed; incremental updates to rust-analyzer and rustdoc should be expected alongside adoption.

### 3. Coherence and Model Complexity

**Concern:** Changes to impl resolution could put pressure on the coherence model.

**Mitigation:** The proposal does **not change coherence rules**; it only defers coherence checking until after partial impl aggregation. Rules such as orphan checks and overlapping impl restrictions remain unchanged. The compiler work is still significant, because rustc assumes today that one implementation is one block; the implementation strategy above describes the main risk.

## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

- Splitting large traits into smaller ones — viable, but often semantically unnatural.

- Hiding implementation differences behind macros — leads to harder to debug code.

- Heavy use of modules and wrapper traits — increases indirection and cognitive load.

- Moving method bodies to private inherent methods, which can be in any module, and keeping a short trait impl that calls them. This works today. It requires a forwarding method, with a repeated signature, for each item.

- Using helper traits. A derive can implement a helper trait, handwritten code can implement another, and a blanket impl can combine them into the full trait. This also works today, including with trait objects, and lets a derive supply part of the behavior. It needs extra traits and forwarding methods, implementers no longer implement the trait itself, and it is only available to whoever controls the trait.

- Applying an attribute macro to the impl block, which can insert methods into it. This works today with procedural macros. The macro does not see the type definition, and the handwritten methods must still be in one block.

- Delegation ([rust-lang/rfcs#3530](https://github.com/rust-lang/rfcs/pull/3530), open, with an unstable implementation as `fn_delegation`). `reuse other_module::method;` inside an impl removes the repeated signature, so it covers most of the need to move method bodies to other modules. The impl must still list or glob the delegated items in one place, and it cannot receive items from a derive. The two features could coexist.

- Specialization ([RFC 1210](https://rust-lang.github.io/rfcs/1210-impl-specialization.html), unstable). A blanket `default impl` can supply some items and a more specific impl the others. It cannot split an implementation between two impls with the same header, which still conflict.

- Supertrait `auto impl` ([rust-lang/rfcs#3851](https://github.com/rust-lang/rfcs/pull/3851), open, and an accepted [2026 project goal](https://goals.rust-lang.org/2026/supertrait-auto-impl.html)). It would make it easier to move items of a trait to a new supertrait without breaking implementers. It addresses how a trait is defined, while partial impl blocks address how one implementation is written.

- Naming the impl header and reusing the name in other blocks, as suggested on Internals. This avoids repeating long headers, but needs new syntax for naming an impl. It could be added later.

None of these fully address the ergonomic problem of realistic large impl bodies without either semantic tradeoffs or additional complexity.

### Why the `partial` keyword?

Without a marker, a reader could not tell whether an impl is complete, and two accidental implementations could be merged silently instead of being rejected. An attribute such as `#[partial]` would also work, but the marker changes the meaning of the block, and a contextual keyword states that more directly. One objection raised on Internals is that inherent impls can be split without a keyword, so requiring one here may confuse learners.

### Why crate scope?

Restricting blocks to the module of the type would limit scattering, but Rust does not restrict where other impls are placed within a crate. The scope cannot be wider than a crate, because the compiler must see every block to check that the implementation is complete.

### Could this be a library or macro?

A macro can add items to an impl from the inside, and an attribute macro can rewrite the impl it is applied to. No macro can combine separate impls written in different modules, because each macro sees only its own input.

### Impact of not doing this

Code that needs this keeps using forwarding methods or macros. Nothing becomes impossible to express, but a derive that implements only part of a trait keeps requiring helper traits or a similar workaround.

### Summary of benefits

- Improves maintainability of large trait implementations

- Enables modular organization of code without trait pollution

- Works with macros and conditional compilation

- Preserves Rust’s existing semantic guarantees

## Prior art
[prior-art]: #prior-art

- **C#** has [partial types](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods). Every part must use the `partial` keyword and be in the same assembly, the same rules proposed here. The documentation presents separating generated code from handwritten code as a main use, which matches the derive use case.

- **Swift** lets an [extension](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/#Declaring-Protocol-Adoption-with-an-Extension) declare that a type conforms to a protocol when its existing members already meet the requirements, so those members do not have to be written together with the conformance.

- **Specialization** ([RFC 1210](https://rust-lang.github.io/rfcs/1210-impl-specialization.html)) uses the term "partial impl" for `default impl`, which supplies items that other impls can inherit or override. The blocks proposed here never override each other.

- **["Idea: partial impls"](https://internals.rust-lang.org/t/idea-partial-impls/22706)** on Internals uses the same syntax with a different meaning: its `partial impl` does not implement the trait by itself, and a separate full impl is still needed.

- This proposal was first discussed in a [pre-RFC on Internals](https://internals.rust-lang.org/t/pre-rfc-partial-impl-blocks/23840).

## Unresolved questions
[unresolved-questions]: #unresolved-questions

- Should headers that differ only in lifetime elision or in associated type projections count as equivalent?
- How do attributes on one block, such as `#[doc]` or `#[diagnostic::do_not_recommend]`, apply to the logical impl?
- How should rustdoc order and link items that come from different blocks?
- If one block defines an associated type as `impl Trait` (unstable), can a method in another block determine the hidden type?
- Should there be a lint for blocks in different modules, and should it be in rustc or Clippy?

## Future possibilities
[future-possibilities]: #future-possibilities

- Derives that generate only part of a trait implementation could become common practice.
- An attribute such as `#[overwritable]`, suggested on Internals, could let a macro generate an item that a handwritten block may replace. It is excluded here because this proposal never chooses between two definitions.
- Named impl headers could avoid repeating long generic headers.
