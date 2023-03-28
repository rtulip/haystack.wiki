Similar to `c`, `Haystack` is not an object oriented language, but it lets you group data together as `struct`s, `enum`s, and `union`s (not covered in this section). Additionally, `Haystack` has _some_ support for algebraic data types, called `enum structs`. 

## Structures
You can define a structure at the top level of a program, like so:
```rust
struct Pair {
    u64: first
    u64: second
}
```

Just like in function signatures, the type comes before the identifier. Unlike in function signatures, the identifiers are _mandatory_.

### Creating and Using Structs
The `cast` keyword allows you to group data on top of the stack into a struct
```rust
fn main() {
    1 2 cast(Pair) as [pair]
}
```

Struct members can be accessed using the `::` like so:
```rust
fn main() {
    1 2 cast(Pair) as [pair]
    pair::first  println
    pair::second println
}
```

Though, struct members are _private_ by default, so the code as written will not actually compile yet.
```
[examples/user_defined_types.hay:9:5] Error: Type Error: Cannot access struct `Pair` member `first` as it is declared as private.
    [examples/user_defined_types.hay:2:8]: struct `Pair` declared here
```

We can make the members public by adding the `pub` keyword before the types:
```rust
// Note: this isn't actually done inside `examples/user_defined_types.hay`
struct Pair {
    pub u64: first
    pub u64: second
}
```

### Accessing Private Members
In order to access a Struct's private members, it has to be done inside an `impl` block within the `struct` definition. Let's keep our `Pair` struct the way it was (with private members), and write functions to de-structure the `Pair` into the `first`, `second` or both.

```rust
struct Pair {
    u64: first
    u64: second
impl:

    // Can access the private members of `Pair` in functions defined here.
    fn Pair.first(Pair: p)  -> [u64]     { p::first }
    fn Pair.second(Pair: p) -> [u64]     { p::second }
    fn Pair.split(Pair: p)  -> [u64 u64] {
        p::first
        p::second
    }
}
```

__Note:__ There's nothing special about the `Pair.XXX` format here. This format just makes it clear that these functions are called on a `Pair`.

Now that we have those functions, we can re-write the `main` function to use them:
```rust
fn main() {
    1 2 cast(Pair) as [pair]
    "first:  " print pair Pair.first println
    "second: " print pair Pair.second println
    pair Pair.split
    "second: " print println
    "first:  " print println
}
```
Which now compiles and outputs:
```
first:  1
second: 2
second: 2
first:  1
```

## Enumerations
`Haystack` has _very_ basic support for `enum`s. You can create an `enum` like so:
```
enum Colour {
    Red
    Green
    Blue
}
```

You can then create an instance of an `enum` with the `::` syntax again. The only operation you can do is compare them with either `==` or `!=`.
```rust
fn main() { 
    // ...
    "Red and green the same colour: " print
    Colour::Red Colour::Green == println // prints false
}
```

## Enum Structs
Sometimes you want to define a structure that can be in one of multiple states. We can _combine_ `enums` and `structs` to do just this:
```
// This example blatantly stolen from rust by example.
enum struct WebEvent {
    []               : PageLoad,   // Enum like with a empty tuple as data 
    []               : PageUnload, // (more on tuples in the next chapter)
    char             : KeyPress,   // Just a `char` type 
    String           : Paste,      // Just a `String`
    { u64: x u64: y }: Click       // Named Tuple with an x and y coordinate.
}
```

Enum-structs are very powerful, but require a bit more explanation, which we'll do later. , We'll see more about this later.

## Next steps
That's all the ways you have to define your own types! Sometimes you don't want to have to create a structure to group data together. Next we'll look at creating [Tuples](Tuples)


