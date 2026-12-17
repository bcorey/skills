---
name: bcorey-rust
description: Apply the user's Rust design preferences whenever writing, editing, or refactoring Rust code, including snippets and changes to .rs files.
---

## Start with the caller

- Apply every guideline below only to behavior a real caller needs
- Before adding an API or abstraction, identify the existing caller or the caller being implemented in this change
- Keep the implementation as simple as that use allows and skip speculative conveniences

Always optimize the design for the happy path.
Avoid `Option` and use types to catch problems at compile time whenever possible.
Before adding a struct field, consider whether generalizing an existing field could cover the new case.

## API design

- Add a public getter only when an external caller needs to read that field

- Prefer descriptive enums over boolean parameters to make calls like `render(true, false)` self-explanatory
- When borrowing, prefer `&[T]` and `&str` over `&Vec<T>` and `&String`
- Prefer iterator combinators when they express intent clearly
- Prefer associated functions on the relevant type for constructors and type-specific operations that need no receiver
- Introduce generics and traits only when a concrete use case warrants the abstraction

## Invalid states

- Always seek to make invalid states unrepresentable at compile time
- When validity depends on runtime information, use enums to represent only valid states and exhaustive `match` expressions to reject invalid inputs or transitions before constructing a state

## Domain types

- Parse untrusted input into validated domain types at system boundaries so downstream code can rely on their invariants
- Prefer composition by building complex types from smaller types with their own invariants
- Represent known domains with enums or dedicated types instead of passing raw strings through internal APIs
- Wrap distinct domain concepts in newtypes such as `UserId(u64)` and `OrderId(u64)` to prevent accidental interchange
- Keep fields private and enforce invariants through constructors so callers cannot construct invalid values
- Use the narrowest visibility needed, including `pub(super)` and `pub(crate)`
- Match domain enum variants explicitly, avoiding wildcard arms so the compiler flags decisions that need revisiting when a variant is added

## Typestate

- When a struct’s behavior depends on which information it holds, use the typestate pattern to make invalid states unrepresentable and expose each operation only in states that have the required information
- Consume `self` during state transitions, as in `Draft::publish(self) -> Published`, to prevent reuse of the previous state

## Ownership

- Never use mutable output parameters such as `&mut Vec<T>` to return
  newly computed values. Return `Vec<T>` or `Result<Vec<T>, E>` instead.
- Avoid side effects and never mutate caller-owned data through a reference.
- When mutation is necessary, take ownership of the value, mutate it locally,
  and return the modified value, for example `fn draw(mut image: Image) -> Image`.

## Error handling

- No degraded behavior or fallbacks
- Prefer `?` to propagate errors without manual matching
- Prefer `let else` when a failed pattern match should exit early and keep the happy path unindented
- Prefer domain-specific error enums over strings so callers can handle failures exhaustively
- `Err` or a panic, as appropriate for the surrounding code

## Standard traits

- Implement standard traits such as `Default`, `AsRef`, and `Iterator` only when a caller needs them and their semantics fit the type
- Prefer `#[derive(...)]` over handwritten implementations when the derived semantics are correct

## Type conversions

- Implement only the conversion directions callers use

- For infallible conversions, implement `From<Source> for Destination` and put the mapping in the trait implementation so callers can use `Destination::from(source)` or `source.into()`
- For fallible conversions, implement `TryFrom<Source> for Destination` and keep the mapping in the trait implementation so callers can use `Destination::try_from(source)` or `source.try_into()`

## Enum text conversions

- Implement `FromStr` only when a caller needs to parse text into the enum
- Implement `Display` only when a caller needs to format the enum as text
- If a CLI only reads a mode from an argument, implement `FromStr` alone

## Before finishing

- Review every added or modified function signature against this skill.
- Check each changed function for side effects and remove unnecessary ones.
- Replace mutable input references, including `&mut self`, with owned values
  and verify that each modified input is returned to the caller.
