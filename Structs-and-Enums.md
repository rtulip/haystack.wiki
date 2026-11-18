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
The `pack` takes in a type's members as well as a type witness and constructs the type. `#T` will push the a type witness `T` onto the stack. So to construct a `Pair` we can do this:
```rust
fn main() {
    1 2 #Pair pack as [pair]
}
```

Struct members can be accessed using the `::` like so:
```rust
fn main() {
    1 2 #Pair pack as [pair]
    pair::first  println
    pair::second println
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

## Enumerations
`Haystack` has basic support for `enum`s. You can create an `enum` like so:
```rust
enum Colour {
    Red
    Green
    Blue
}
```

You can then create an instance of an `enum` with the `pack` syntax again.
```rust
fn main() { 
    // ...
    #Colour::Red pack drop
}
```

## Variants as unique types

You may have noticed that `#Colour::Red` implies that `Colour::Red` is a type, and it is! You can specify that you expect to accept or provide a specific variant if you desire.
```
fn Clour.Red() -> [Colour::Red] { #Colour::Red pack }

// Compiler error: Expected `Colour::Blue` but found `Colour::Red` instead.
fn Clour.Blue() -> [Colour::Blue] { #Colour::Red pack } 
```

A variant is a subtype of it's parent enum, so it can be generalized into one:
```
// We don't _have_ to specify that we're giving a variant.
fn Colour.Red() -> [Colour] { #Colour::Red pack }

// We can take all variants of Colour as an input to `Colour.take`
fn Colour.take(Colour) drop

fn main() {
    #Colour::Red pack 
    // no conversion required
    Colour.take
}
```


## Data in enums
Sometimes you want to attach data to different enum states. This can be done by putting `type: Identifier` We'll cover how to `match` 
```rust
// This example blatantly stolen from rust by example.
enum WebEvent {
    PageLoad         // Enum like with a empty tuple as data 
    PageUnload       // (more on tuples in the next chapter)
    char: KeyPress   // Just a `char` type 
    String: Paste    // Just a `String`
    (u64 u64): Click // Tuple with an x and y coordinate.
}
```

## Next steps
That's all the ways you have to define your own types! Sometimes you don't want to have to create a structure to group data together. Next we'll look at creating [Tuples](Tuples)
