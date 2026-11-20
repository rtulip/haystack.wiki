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

## Generic Data Types
Generics aren't limited to only being used in functions. `Struct`s and `enum structs`s can also be generic.

For example, you can create a data structure which is a pair of _any_ type.

```rust
struct Pair<T> {
    T: first
    T: second
}
```

We can then create an instance of our `Pair` like this:
```rust
fn main() {
    1 2 #Pair pack 
    "Hello" "World" #Pair pack
    // ...
}
```

The compiler will tell you if it can't determine a consistent type for `T` in our pair if we give it two different types:
```rust
fn main() {
    1 "Hello" #Pair pack drop
}
```
Outputs:
```
[examples/tutorial/10_generics.hay:9:21] Error: Incorrect Arguments when calling `pack`
    [Note]: Expected: [Str Str]
    [Note]: Found   : [u64 Str]
    [Note]: Type `Str` is incompatible with `u64`
```

Notably, you can also be specific about which types you want to pack.
```rust
fn main() {
    1 2 #Pair<Str> pack
    //       ~~~~~ Specify T is Str
}
```

And now you'll get an error message just like any concrete `struct`:
```
[examples/tutorial/10_generics.hay:9:21] Error: Incorrect Arguments when calling `pack`
    [Note]: Expected: [Str Str]
    [Note]: Found   : [u64 u64]
    [Note]: Type `Str` is incompatible with `u64`
```

You can also create generic `enum` using all the same principals.

For example, the `Option` type is defined in the standard library (`std/option.hay`) like this:
```rust
enum Option<T> {
    T: Some
    None
}
```

We can create an `Option` with a `pack`, or with some constructors defined in the same file.
```rust
fn main() {
    12345 #Option::Some pack println // prints `Some(12345)`
    #Option<u64>::None  pack println // prints `None`
}
```

Notice that when we create an `Option::None`, that we need to specify a type for `T`. This is because the `None` variant of the `Option` type has no information about what `T` should be, so the compiler can't tell. There's a general-purpose helper to provide these annotations in the standard library called `hint`.

```
fn hint<T>(T Type<T>) -> [T] drop
```
The hint function takes a type and constrains the top element of the stack to that type. This can be used like this:

```
fn main() {
    Option.None #Option<u64> hint println
}
```


## Next Steps
Now that we've seen that we can write generic data structures and functions, let's next look at [Pointers and Mutability](Pointers-and-Mutability).
