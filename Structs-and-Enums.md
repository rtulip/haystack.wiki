Similar to `c`, `Haystack` is not an object oriented language, but it lets you group data together as `struct`s, `enum`s, and `union`s (not covered in this section). Additionally, `Haystack` has _some_ support for algebraic data types, called `enum structs`. 

## Structures
You can define a structure at the top level of a program, like so:
```rust
struct Pair {
    pub u64: first
    pub u64: second
}
```

Just like in function signatures, the type comes before the identifier. Unlike in function signatures, the identifiers are _mandatory_. Optionally, members can be marked as public with the `pub` keyword.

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

### Accessing Private Members
In order to access a Struct's private members, it has to be done inside an `impl` block within the `struct` definition. Let's keep our `Pair` struct the way it was (with private members), and write functions to de-structure the `Pair` into the `first`, `second` or both.

```rust
struct Pair {
    u64: first
    u64: second
impl:

    // Can access the private members of `Pair` in functions defined here.
    fn Pair.new(u64 u64)    -> [Pair] cast(Pair)
    fn Pair.first(Pair: p)  -> [u64] p::first
    fn Pair.second(Pair: p) -> [u64] p::second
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
    1 2 Pair.new as [pair]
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

Note, you cannot use the `cast` expression for a structure if _any_ members are private oustide of an `impl` section. This is why we had to use the `Pair.new` function in the previous snippet. If you don't you'll get the following error:
```
[examples/user_defined_types.hay:20:9] Error: Cannot cast to type `Pair` because it has private members.
```

## Enumerations
`Haystack` has _very_ basic support for `enum`s. You can create an `enum` like so:
```rust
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
```rust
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


