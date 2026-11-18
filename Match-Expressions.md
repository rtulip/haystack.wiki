# Introduction
`Haystack`'s `enums` are simple algebraic data types. These represent structures which can be in one of a select few states.

## Syntax
As seen in the [Structs and Enums](Structs-and-Enums), we can define an enum with attached data like so:

```rust
enum Message {
    Quit
    Str       : Write
    (u8 u8 u8): RGB
    (u64 u64) : Move // (x y)
}
```

In this example, a `Message` can be in one of 4 states: `Quit`, which has no associated data; `Write`, which has a `Str` as it's data; `RGB`, which has a tuple of three `u8`s to represent the Red, Green, and Blue values; and `Move`, which has a tuple of `u64` representing an x and y delta.

For example:
```rust
fn Message.Quit() -> [Message::Quit] {
    #Message::Quit pack
}
fn Message.Write(Str) -> [Message::Write] {
    #Message::Write pack
}
fn Message.RGB(u8 u8 u8) -> [Message::RGB] {
    #(u8 u8 u8) pack
    #Message::RGB pack
}
fn Message.Move(u64 u64) -> [Message::Move] {
    #(u64 u64) pack
    #Message::Move pack
}
```

## Match
Unlike with a `struct`, we cannot just access an `enum struct`s members, since we don't know what variant it is. This is where the `match` expression comes in. The `match` expression allows you to determine the variant of an `enum struct` and get access to the appropriate data.

For example:
```rust
fn Message.handle(Message) {
    match {
        Message::Move { drop "This is a Message::Move" }
        Message::RGB  { drop "This is a Message::RGB"  }
        else  "Either Message::Quit or Message::Write"
    }
    println
}
``` 

Notably, each variant __must__ be handled inside a `match` expression, and `else` can be used as a catch-all.

Variants' inner types are pushed onto the stack before the match body is executed. This is why `drop` is required in the example above.
```rust
fn Message.handle(Message) {
    match {
        Message::Move {
            unpack as [x y]
            "Move x: " print x println
            "Move y: " print y prinltn
        }
        Message::RGB {
            unpack as [r g b]
            "(R: " print r print
            ", G: " print g print
            ", B: " print b print
            ")"     println
        }
        Message::Write {
            "Write(" print 
                     print 
            ")" println
        }
        Message::Quit {
            // Nothing is pushed since Message::Quit has no data 
            "Quit" println
        }
        // `else` not needed, since all 4 cases are handled.
    }
}

fn main() {
                   Message.Quit  Message.handle // prints `Quit`
    "Hello World"  Message.Write Message.handle // prints `Write(Hello World)`
    0xFFu8 0u8 0u8 Message.RGB   Message.handle // prints `(R: 255, G: 0, B: 0)
    5 10           Message.Move  Message.handle // prints `Move x: 5
                                                //         Move y: 10`
}
```

## Match as a Single Expression.
As an aside, `match` expressions are also a single expression, so we can reduce some "rightward drift" in the `Message.handle` function, by using the "single expression body" feature of functions:

```rust
fn Message.handle(Message) match {
    Message::Move {
        unpack as [x y]
        "Move x: " print x println
        "Move y: " print y prinltn
    }
    Message::RGB {
        unpack as [r g b]
        "(R: " print r print
        ", G: " print g print
        ", B: " print b print
        ")"     println
    }
    Message::Write {
        "Write(" print 
                 print 
        ")" println
    }
    Message::Quit {
        "Quit" println
    }
}
```

## Nested match
Because match bodies are also just a single expression, we can nest match expressions pretty easily:
```rust
fn process<T>(T) { ... }
fn fallback() { ... }
fn handle_error<E>(E) { ... }

fn example<T E>(Result<Option<T> E>) match {
    Result::Ok match {
        Option::Some process
        Option::None fallback
    }
    Result::Err handle_error
}
```

## Next Steps
Now that we've seen how `match` expressions work, let's have a look at [Tuples](Tuples)