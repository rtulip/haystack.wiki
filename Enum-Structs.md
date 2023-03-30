# Introduction
`Haystack` has some simple algebraic data types, called `enum structs`. These represent structures which can be in one of a select few states.

## Syntax
Just like structures, an `enum struct` is defined by a set of types with mandatory identifiers.

```rust
enum struct Message {
    []               : Quit
    Str              : Write
    [u8 u8 u8]       : RGB
    { u64: x u64: y }: Move
}
```

In this example, a `Message` can be in one of 4 states: `Quit`, which has no associated data (represented by the empty tuple `[]`); `Write`, which has a `Str` as it's data; `RGB`, which has a tuple of three `u8`s to represent the Red, Green, and Blue values; and `Move`, which has a named tuple of `u64` representing an x and y delta.

You can create an `enum struct` in much the same way you would a `struct`, using the `cast` expression. The only difference is that you must be explicit about which variant you're casting to.

For example:
```rust
fn main() {
    []               cast(Message::Quit)
    "Hello World"    cast(Message::Write)
    [0xFFu8 0u8 0u8] cast(Message::RGB)
    [5 10]           cast(Message::Move)
}
```

### Syntactic Sugar
There is a _little_ bit of syntactic sugar to make creating `enum struct`s with no associated data a little bit nicer. If an `enum struct` variant has an `[]` as it's data type, then you can create it just as you would a normal `enum` variant.

For example:
```rust
fn main() {
    Message::Quit
}
```

__NOTE__: This does not work with _generic_ `enum struct`s yet, shockingly this will take a lot of effort to do. It is a goal though.

## Match
Unlike with a `struct`, we cannot just access an `enum struct`s members, since we don't know what variant it is. This is where the `match` expression comes in. The `match` expression allows you to determine the variant of an `enum struct` and get access to the appropriate data.

For example:
```rust
fn Message.handle(Message) {
    // the `match` expression consumes an `enum struct` from the top of the stack.
    match {
        // cases are indicated by the variant, followed by a block.
        Message::Move { "This is a Message::Move" println }
        Message::RGB  { "This is a Message::RGB"  println }
        else { "Either Message::Quit or Message::Write" println } 
    }
}
``` 

Notably, each variant __must__ be handled inside a `match` expression, and `else` can be used as a catch-all.

To gain access to a variant's data, you can use an `as` expression to bind the data to an identifier.
For example:
```rust
fn Message.handle(Message) {
    match {
        Message::Move as [move] {
            "Move x: " print move::x println
            "Move y: " print move::y prinltn
        }
        // Tuple destructuring still works here.
        Message::RGB as [[r g b]] {
             "(R: " print r print
            ", G: " print g print
            ", B: " print b print
            ")"     println
        }
        Message::Write as [str] {
            "Write(" print str print ")" println
        }
        // You can even bind the empty tuple if you really want to...
        Message::Quit as [empty] { 
            "Quit: " print empty println
        }
        // `else` not needed, since all 4 cases are handled.
    }
}

fn main() {
                          Message::Quit   Message.handle // prints `Quit: []`
    "Hello World"    cast(Message::Write) Message.handle // prints `Write(Hello World)`
    [0xFFu8 0u8 0u8] cast(Message::RGB)   Message.handle // prints `(R: 255, G: 0, B: 0)
    [5 10]           cast(Message::Move)  Message.handle // prints `Move x: 5
                                                         //         Move y: 10`
}
```

## Match as a Single Expression.
As an aside, `match` expressions are also a single expression, so we can reduce some "rightward drift" in the `Message.handle` function, by using the "single expression body" feature of functions:

```rust
fn Message.handle(Message) match {
    Message::Move as [move] {
        "Move x: " print move::x println
        "Move y: " print move::y prinltn
    }
    Message::RGB as [[r g b]] {
         "(R: " print r print
        ", G: " print g print
        ", B: " print b print
        ")"     println
    }
    Message::Write as [str] {
        "Write(" print str print ")" println
    }
    Message::Quit as [empty] { 
        "Quit: " print empty println
    }
}
```

## Next Steps
Now that we've seen `enum struct`s, let's have a look at [Generics](Generics)