- Feature Name: `unsafe_global_asm`
- Start Date: 2026-10-06
- RFC PR: [rust-lang/rfcs#4014](https://github.com/rust-lang/rfcs/pull/4014)
- Rust Issue: [rust-lang/rust#0000](https://github.com/rust-lang/rust/issues/167042)

## Summary
[summary]: #summary

Require `unsafe` for usage of the built-in `global_asm` macro.

## Motivation
[motivation]: #motivation

The `global_asm` macro can be used to cause undefined behaviour by overwriting symbols.
The use of this macro is currently not marked as unsafe in any way.
New syntax is required to close this unsoundness, because it is currently not possible to mark a macro
invocation as unsafe.

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

When declaring a function in a `global_asm` macro like this

```rust
global_asm!("
.globl write
write:
ret
");
```
it will cause Rust to generate a globally visible function with the linker name `write`.
Code that wants to call the POSIX `write` function might call this one instead.
This can lead to UB if:
- the assembly does not follow the ABI of the `write` function correctly.
- the assembly behaves in a way that is incompatible with the contract of the `write` function.

To avoid this `global_asm` must not declare functions or globals whose names clash with other functions or globals.
Since the compiler in general cannot check this it must be done by the programmer.
The syntax for discharging the safety obligation is an item-level unsafe block.

```rust
/// SAFETY: there is no other global function named `my_own_write`. No other symbols are declared.
unsafe {
  global_asm!("
  .globl my_own_write
  my_own_write:
  ret
  ");
}
```

## Reference-level explanation
[reference-level-explanation]: #reference-level-explanation

The `global_asm` macro is considered unsafe and (starting from the next edition) can only be invoked if it is inside of an
item-level unsafe block.
No other macro or item can be placed inside of such an unsafe block.
For every type of item except for macros this is enforced in the grammar.

```rust
use std::arch::global_asm as my_asm;
unsafe {
  global_asm!(""); // allowed on all editions

  my_asm!(""); // also allowed

  my_macro!(); // ERROR

  struct A(); // ERROR
}

global_asm!(""); // ERROR on next edition, warn on older editions
```

To keep backwards compatibility using the `global_asm` macro without `unsafe` on older editions is not
a hard error, but is linted against.

A new type of item, `UnsafeBlockItem` is added. It does not allow visibility specifiers.
```grammar,items
Item ->
    OuterAttribute* ( VisItem | MacroItem | UnsafeBlockItem )
```

`UnsafeBlockItem` has the following grammar:
```grammar,items
UnsafeBlockItem ->
    `unsafe` `{`
        InnerAttribute*
        (
          OuterAttribute*
          MacroInvocationSemi
        )*
    `}`
```

It allows macro invocations with attributes.

The (currently unimplemented) feature [`global_asm_in_statement_position`](https://github.com/rust-lang/rust/issues/156965)
allows using `global_asm` in more positions. In statement positions unsafe blocks already exists.
The feature will be adjusted to require `global_asm` to be placed inside of such a unsafe block on all editions.

## Drawbacks
[drawbacks]: #drawbacks

- Disallowing the old syntax is a breaking change.
- It makes `global_asm` more special since users can't require the use of `unsafe` for their own macros.
- If unsafe macros would ever be allowed the syntax should be consistent, so this limits the possibilities.
- This syntax implies a lot of generality and the current limitations might be confusing for users.

## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

- **Do Nothing**: This unsoundness stays open.
  As [RFC 3324](https://github.com/rust-lang/rfcs/blob/master/text/3325-unsafe-attributes.md) argues, having the `unsafe_code` lint warn against this is not enough,
  because the lint is opt-in, while Rust has "safety by default".
- **Disallow the old syntax on all editions**: This would break all Rust code that uses `global_asm`.
- **Other syntax**: There are a couple of alternatives.
  - It could be renamed to something like `unsafe_global_asm`. This is less helpful when the macro is imported with a different name.
  - It could require `unsafe` as part of its syntax (`global_asm!(unsafe {".."})` or `global_asm!(unsafe "..")`).
  - It could require an `#[unsafe]` or `#[unsafe()]` attribute, which wouldn't require the grammar of Rust to change.
  - It could require `unsafe` directly before the macro invocation (previous version of this RFC).
    Due to the precedent of unsafe function definitions it would be unclear if the safety obligation is created or discharged.

## Prior art
[prior-art]: #prior-art

Especially [RFC 3324](https://github.com/rust-lang/rfcs/blob/master/text/3325-unsafe-attributes.md), which made `no_mangle`
and similar attributes require `unsafe` is very similar to this RFC.
In both cases
- the unsoundness is related to symbols of items.
- the problematic feature was stabilised a long time ago.
- new syntax had to be added to mark the unsafety.
- the new syntax could be extended to unsafe macros in the future.
- the old syntax is only disallowed on a new edition.

The `unsafe_code` lint currently already fires on uses of `global_asm` with the note:
"using this macro is unsafe even though it does not need an `unsafe` block".
Something that is considered unsafe, but does not require an unsafe annotation to use is not a useful
concept. That `unsafe` marks *every* part of the code that requires special care is a big part of rusts safety story.

Item-level const blocks, for which there is no RFC, only a [tracking issue](https://github.com/rust-lang/rust/issues/149226)
use similar syntax to create anonymous constants.
Aside from the syntax the two features don't share many similarities, as const blocks include statements, not items.

## Unresolved questions
[unresolved-questions]: #unresolved-questions

**Rollout of the lint / if this should be done across all editions**: I don't see much advantage of breaking this code on older editions.

## Future possibilities
[future-possibilities]: #future-possibilities

Users could be allowed to declare their own macros as unsafe. Then those macros would also have to be placed in an unsafe block,
in both item and statement position.

More types of items might be allowed inside of unsafe blocks.
The behaviour of items in item-position unsafe blocks and items in
statement-position unsafe blocks should stay the same to avoid confusion.
This means that for example implementations of unsafe traits should require to be marked as unsafe even if they are
in an unsafe block.


