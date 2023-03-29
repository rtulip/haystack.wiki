# Introduction
`Haystack` has some simple algebraic data types, called `enum structs`. These represent structures which can be in one of a select few states.

## Syntax
Just like structures, an `enum struct` is defined by a set of types with mandatory identifiers.

```rust
enum struct Message {
    []               : Quit
    Str              : Write
    [u64 u64 u64]    : RGBColour
    { u64: x u64: y }: Move
}
```

In this example, a `Message` can be in one of 4 states: `Quit`, which has no associated data (represented by the empty tuple `[]`); `Write`, which has a `Str` as it's data; `RGBColour`, which has a tuple of three `u64`s to represent the Red, Green, and Blue values; and `Move`, which has a named tuple of `u64` representing an x and y delta.

