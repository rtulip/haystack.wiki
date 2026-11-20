Similar to `c`, `Haystack` is not an object oriented language, but it lets you group data together as `struct`s, `enum`s, and `union`s (not covered in this section). Additionally, `Haystack` has _some_ support for algebraic data types, called `enum structs`. 

## Structures
You can define a structure at the top level of a program, like so:
```rust
struct Pair {
    u64: left
    u64: right
}
```

Just like in function signatures, the type comes before the identifier. Unlike in function signatures, the identifiers are _mandatory_. 

### Creating and Using Structs
The `pack` takes in a type's members as well as a type witness and constructs the type. `#T` will push the a type witness `T` onto the stack. So to construct a `Pair` we can do this:
```rust
fn Pair.new(u64: left u64: right) -> [Pair] {
    left right #Pair pack
}
```

Struct members can be accessed using the `::` like so:
```rust
fn Pair.left(Pair: p) -> [u64] p::left
fn Pair.right(Pair: p) -> [u64] p::right
```

__Note:__ There's nothing special about the `Pair.XXX` format here. This format just makes it clear that these functions are called on a `Pair`.

We can also use the `unpack` expression to destructure the `Pair` into it's constituent parts:
```rust
fn Pair.split(Pair) -> [u64 u64] unpack
``` 

Now that we have those functions, we can use them like so:
```rust
fn main() {
    1 2 Pair.new as [pair]
    "left:  " print pair Pair.left println
    "right: " print pair Pair.right println
    pair Pair.split
    "right: " print println
    "left:  " print println
}
```
Which now compiles and outputs:
```
left:  1
right: 2
right: 2
left:  1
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
    #Colour::Red pack
}
```

## Variants as unique types

You may have noticed that `#Colour::Red` implies that `Colour::Red` is a type, and it is! You can specify that you expect to accept or provide a specific variant if you desire.
```
fn Colour.Red() -> [Colour::Red] { #Colour::Red pack }
fn Colour.Blue() -> [Colour::Blue] { #Colour::Red pack } 
```

Variant types are type-checked to ensure they match correctly:
```
[examples/tutorial/07_enums.hay:12:4] Error: Incompatible Stacks at end of function
    [Note]: Expected: [Colour::Blue]
    [Note]: Found   : [Colour::Red]
    [Note]: Type `Colour::Blue` is incompatible with `Colour::Red`
```

A variant is a subtype of it's parent enum, so it can be generalized into one:
```
fn Colour.Green() -> [Colour] { #Colour::Green pack }
fn Colour.take(Colour) drop

fn main() {
    #Colour::Red pack Colour.take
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

Just like with structs, members with data consume the data with the `pack` expression:
```rust
fn Webpage.KeyPress(char) -> [WebEvent::KeyPress] { #Webevent::KeyPress pack }
```

## Next steps
That's all the ways you have to define your own types! Let's explore how to use enums with the [Match Expression](Match-Expressions).
