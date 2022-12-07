In the previous chapter, we looked at putting multiple things on the stack. This created a small program that was difficult to read, and hard to understand at a glance. Variables help improve readability and make working on larger pieces of code much, much easier. You can find this example under `examples/variable.hay`.

## The `as` Expression
Creating variables is done with an `as` expression like this:
```
include "std.hay"
fn main() {
    1 2 as [one two]
}
```

Any number of elements can be bound at a time, and the lowest element on the stack is bound to the left-most identifier. Each element bound to an identifier is consumed from the stack. You can then use an identifier to _copy_ the element and push it to the stack again like so:

```
include "std.hay"
fn main() {
    1 2 as [one two]
    one println
    two println
    two println
    one println
}
```

## Scoping

Identifiers remain available for as long as they are in scope. You can optionally, choose to start a new block with the `as` expression:
```
include "std.hay"
fn main() {
    1 2 as [one two] { 
        one println
        two println
        two println
        one println
    }
    // one -- uncomment this to see the compiler error
}
```

## Next Steps
That's all it takes to make variables. This one feature is what makes most of this language work! 

Next, we'll look at writing some [Functions](Functions) using what we just learned.
