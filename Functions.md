Now that we've gone over how to make variables, lets start writing some functions. You can find the final code in `examples/function.hay`

## Getting Started
Lets start off easy, by writing a wrapper function for the `+` operator. It should take in two numbers (`u64`), and return their sum. For this section, lets look at a finished, verbose, implementation; then look at how it's built; then lets make it more concise.

```rust
fn my_add(u64: left u64: right) -> [u64] {
    left right +
}
```

Ok, that's a lot of syntax; let's break it down. 

You've seen the function declaration before when defining the `main` function: `fn my_add`. 

Next we define the inputs: `(u64: left u64: right)`. `u64: left` says that the first input should be a `u64` and it will be assigned as a variable to the identifier `left`. The same is true for `u64: right`, only with a different identifier. __Note:__ inputs are separated by __white space__ and __NOT__ with commas.

Then we define the output(s): `-> [u64]`. The arrow (`->`) notes that the function returns something. The return type(s) are listed between the square brackets. In this case a single `u64`. As we'll see a later, you can easily return _multiple_ things from a function in `Haystack`.

Then we have the body, just like we've seen in the `main` functions from previous chapters.

## Syntactic Sugar
As an educational example, lets simplify `my_add` as much as `Haystack` will allow. The first thing to note is that assigning variable names to function arguments is _optional_ syntactic sugar. These two snippets are actually equivalent and both compile:
```rust
fn my_add(u64: left u64: right) -> [u64] {
    left right +
}

fn my_add2(u64 u64) -> [u64] {
    as [left right]
    left right +
}
```

## One Liner
Notice, that in `my_add2`, we bind the variables `left` and `right` and then immediately put them onto the stack in the same order? While having the named variables makes writing larger functions easier to read, in small cases like this we can actually omit them, without compromising readability. In this case, we can simplify things significantly by removing them:
```rust 
fn my_add3(u64 u64) -> [u64] { + }
```

## One Character
__NOTE__: This is an experimental feature, which may change in the future!

_Technically_ Haystack considers a function body to be a single _expression_, where an _expression_ is just a single _unit_ of code. For example, literals, operators, and function calls are all single _expressions_. A _block_ is also considered a single expression, which may have many sub-expressions. There are other _complex_ expressions which, like blocks, can also have sub-expressions, such as `if-else` expressions, and loops (you'll see this later).

Given the body of `my_add3` is just a block with a single expression (the `+` operator), the block itself isn't actually necessary. So we can reduce entire function body into a single character:
```rust
fn my_add4(u64 u64) -> [u64] +
``` 

Again, this is an experimental feature, so don't worry about it too much. You can always wrap your function in a block to make it easier.

## Multiple Return Values
Because a function 'returns' a value by leaving it on the stack at the end of the function, there's nothing stopping you from returning multiple things at a time.

```rust
fn push_nums() -> [u64 u64 u64] { 1 2 3 }
```

## Type Checking
It hasn't been mentioned too much up until now, but the `Haystack` compiler will help you out, make sure that each function is called with the correct inputs, and returns the correct outputs. 

```rust
fn push_nums_bad() -> [u64 u64 u64] { 1 true 3 }
```
Outputs:
```
[examples/tutorial/05_functions.hay:18:4] Error: Incompatible Stacks at end of function
    [Note]: Expected: [u64 u64 u64]
    [Note]: Found   : [u64 bool u64]
    [Note]: Type `u64` is incompatible with `bool`
```

## Next Steps
Now that we can create functions, let's write a Fibonacci sequence generator which will introduce [Loops and Branching](Loops-and-Branching)

