The goal of this chapter is to write a function which will generate the `nth` [Fibonacci Number](https://en.wikipedia.org/wiki/Fibonacci_number). As a reminder the sequence can be calculated like this:
```
Fib:
  Fib(0) => 1
  Fib(1) => 1
  Fib(n) => Fib(n-1) + Fib(n-2)
```

## Base Cases
To write this function, we'll do it recursively, as it was defined earlier. To do this we need to define the base cases. For this example, I'm intentionally being verbose.

```rust
fn fib(u64: n) -> [u64] {
    n 0 == if {
        1
    } else n 1 == if {
        1
    } else {
        // todo ... 
    }

}
```

Again this syntax is a bit different than what you may have seen in other languages. In `Haystack` the `if` expression will consume a `bool` from the top of the stack, and enter the block if it's true. If the condition was false, then it will jump to the end of the block and check any other conditions.

`Haystack` will check that each branch of an if condition produces the same types on the stack. This example will fail at compile time:
```rust
fn foo(u64: n) {
    n 10 > if {
        "Greater than 10"
    } // There's an implicit `else` branch here that does nothing.
}
```
Outputs:
```
[examples/loops_and_branching.hay:2:12] Error: Type Error: If block creates stacks of diferent shapes
    [Note]: Each branch of if block must evaluate to the same stack layout.
    [Note]: examples/loops_and_branching.hay:2:12 Branch 1: [Str]
    [Note]: examples/loops_and_branching.hay:3:9 Branch 2: []
```

## Recursion
To finish our `fib` function, we need to handle the recursive case. Try and write it for yourself, and compare with the final product.

<details>
<summary>Full Implementation</summary>

```rust
fn fib(u64: n) -> [u64] {
    n 0 == if {
        1 
    } else n 1 == if {
        1
    } else {
        n 1 - fib
        n 2 - fib +
    }
}
```
</details>

## Test it Out
Now that we have written the `fib` function, let's see it in action
```rust
fn main() {
    0 fib println // prints 1
    1 fib println // prints 1
    2 fib println // prints 2
    3 fib println // prints 3
    4 fib println // prints 5
    5 fib println // prints 8
}
```

Ok, that looks like what we expected, but printing out the numbers this way is tedious and repetitive. Let's write a loop to print the first 20 Fibonacci numbers.

## Loops
`Haystack` only supports `while` loops right now. Just like with `if` expressions, `while` expressions have a few rules. Let's build up the loop piece by piece.

First, we want to have a counter start at 0, so lets push that onto the stack.
```rust
fn main() {
    0
}
```
Next we'll start our loop with the `while` keyword. This is where the program will return to at the end of the loop
```rust
fn main() {
    0 while
}
```
Next comes the condition. If we're going to print the first 20 numbers, we want to continue if the counter is less than 20. We'll use a function `dup` to copy the top element of the stack. We'll look at how this function works in the chapter about [Generics](Generics). This is needed to make sure we keep a copy of the counter on the stack.

```rust
fn main() {
    0 while dup 20 < 
}
```

The end of the condition is marked with the `do` keyword. This will consume a `bool` from the top of the stack and jump to the end of the `while` loop body if it's `false`, much like the `if` expression.

```rust
fn main() {
    0 while dup 20 < do
}
```

Now comes the body, this is where we'll call the `fib` function, print the result, and increment the counter. Just like functions, this can be any single expression, here we use a block expression.

```rust
fn main() {
    0 while dup 20 < do {
        as [i]        // bind the counter to i
        i fib println // calculate the ith Fibonacci number and print it 
        i 1 +         // push i + 1 back onto the stack. This replaces the counter
    }
}
```

The last thing we need to do is cleanup the counter, since it's still on the stack, but no longer needed. We'll use another function `drop` to do this, which just consumes and discards the top element of the stack. This is equivalent to `as [_] {}`, but easier to read.
```rust
fn main() {
    0 while dup 20 < do {
        as [i]        // bind the counter to i
        i fib println // calculate the ith Fibonacci number and print it 
        i 1 +         // push i + 1 back onto the stack. This replaces the counter
    } drop
}
```

And that's it! Lets run it and see the loop in action:
```
1
1
2
3
5
8
13
21
34
55
89
144
233
377
610
987
1597
2584
4181
6765
```

## While Loop Rules

Loops are probably the hardest thing to get used to in `Haystack` because of how different they are to most other languages, plus they have a few rules:
1. The loop will consume `bool` to be on top of the stack before the body
2. The types on the stack cannot change between iterations. 
Since it's impossible to determine when a loop will exit (in general), `Haystack` requires that whatever was on the stack at the start of the loop (the `while` keyword), must be on the stack at the end of the loop.

For example this will not compile:
```rust
fn main() {
    while true do {
        1
    }
}User Defined Types
```

Output:
```
[examples/loops_and_branching.hay:29:5] Error: While loop must not change stack between iterations.
    [Note]: Stack before loop: []
    [Note]: Stack after loop:  [u64]
``` 

## Next Steps
Next, lets look at creating some data types of our own with [Structs and Enums](Structs-and-Enums)


