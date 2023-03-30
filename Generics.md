In the [Loops and Branching](Loops-and-Branching) chapter, you were introduced to two new functions `dup` and `drop`, which copied the top element of the stack and dropped the top element of the stack respectively. Notably, these functions will work for __any__ type. This is done using Generics

## Writing `dup` and `drop`
You can find the implementation of `dup` and `drop` under `std/prelude.hay`, and they (along with everything else in that file) are included in _every_ `Haystack` program.

Let's look at how these functions are implemented:
```rust
fn drop<T>(T: t) {}
fn dup<T>(T: t) -> [T T] { t t } 
```

The magic sauce that makes these functions work is the generic type parameter `<T>`. The compiler will try and determine what the type `T` is at compile time, and create a copy of the `dup` or `drop` function based on what's on top of stack. This process is called _monomorphization_.

For example
```rust
fn main() {
   12345 drop         // calls drop where T = u64
   "Hello World" drop // calls drop where T = Str
}
```

## Limitations
Currently, the `Haystack` type checker isn't smart enough to type check generic functions __until__ they are monomorphised. So a type checking error like this, wouldn't be caught until the function is called.
```rust
fn foo<T>(T: bar) -> [u64] { true }
```

## Generic Data Types
Generics aren't limited to only being used in functions. `Struct`s and `enum structs`s can also be generic.

For example, you can create a data structure which is a pair of _any_ type.

```rust
struct Pair<T> {
    pub T: first
    pub T: second
}
```

We can then create an instance of our `Pair` like this:
```rust
fn main() {
    1 2 cast(Pair) 
    "Hello" "World" cast(Pair) 
    // ...
}
```

The compiler will tell you if it can't determine a consistent type for `T` in our pair if we give it two different types:
```rust
fn main() {
    1 "Hello" cast(Pair)
}
```
Outputs:
```
[test.hay:7:15] Error: Type Error: Conflict in type resolution
    [Note]: Failed to resolve generic type T
    [Note]: Tried to resolve to both u64 and Str
```

Notably, you can also be specific about which types you want to cast to.
```rust
fn main() {
    1 2 cast(Pair<Str>)
    //           ~~~~~ Specify T is Str
}
```

And now you'll get an error message just like any concrete `struct`:
```
[test.hay:7:9] Error: Type Error: Invalid inputs for `cast(Pair<Str>)`
    [Note]: Expected: [Str, Str]
    [Note]: Found:    [u64, u64]
```

You can also create generic `enum struct` using all the same principals.

For example, the `Option` type is defined in the standard library (`std/option.hay`) like this:
```rust
enum struct Option<T> {
    []: None
    T : Some
}
```

We can create an `Option` with a `cast`, or with some constructors defined in the same file.
```rust
fn main() {
    12345 cast(Option::Some)      println // prints `Some(12345)`
    []    cast(Option<u64>::None) println // prints `None`
}
```

Notice that when we create an `Option::None`, that we need to specify a type for `T`. This is because the `None` variant of the `Option` type has no information about what `T` should be, so the compiler can't tell. Unfortunately, the type system isn't strong enough to resolve types by looking ahead (yet), so we sometimes need to give the compiler a hint. We need to give this hint to the constructors as well, which uses the "turbofish" (`::<T>`) syntax, just like in Rust.

```rust
fn main() {
    12345 Option.Some  // No type hints here
    Option.None::<u64> // Type hint
    //         ~~~~~~~ This is the "turbofish" syntax 
}
```

## Next Steps
Now that we've seen that we can write generic data structures and functions, let's next look at [Pointers and Mutability](Pointers-and-Mutability).
