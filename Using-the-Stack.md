`Haystack` is a stack-based language, but what does that actually mean?

## What is a Stack?
A stack is a last in first out data structure, which is used by all assembly languages (at least to my knowledge). Haystack uses the program stack to store data for operations, calling functions, and returning values. Let's see what this looks like in action

## Printing Numbers
We can print a number in haystack in much the same way as in the `hello.hay` example from the previous chapter. Follow along in a file called `numbers.hay`

```rust
fn main() {
    1 println
}
```

Instead of printing the number right away, lets push a few numbers onto the stack and then print them out
```rust
fn main() {
    1 2 3 4 5
    println
    println
    println
    println
    println
}
```
Before you run this, take a minute to guess what the output will be. Remember, a stack is a last in first out data structure. 
<details>
<summary>See the Output</summary>

```bash
[CMD]: nasm -felf64 examples/numbers_1.asm
[CMD]: ld -o numbers examples/numbers_1.o
[CMD]: ./numbers_1
5
4
3
2
1
```

Was this what you expected? The numbers were printed in reverse order, because the last item in (5) was the first item out.
</details>

## Operators
To show more about how the stack works, lets look at some basic math operators. For example, the `+` operator, takes two numbers from on top of the stack, and pushes the result back onto the stack. For example:
```rust
fn main() {
    1 2 + println // prints `3`
}
```

This notation is called [reverse polish notation](https://en.wikipedia.org/wiki/Reverse_Polish_notation). Using operators in this way means there is no operator precedence, instead each operation is evaluated from beginning (left) to end (right). 

Try and figure out what the result of this more complex operation will be. _Note_: the `*` is the multiplication operator. It works in much the same way as the `+` operator.
```rust
fn main() {
    1 2 + 3 4 5 + * + println 
}
```
Again, take a second to try and figure this out by yourself before just running the program and seeing the output.

<details>
<summary>See the Output</summary>

```bash
[CMD]: nasm -felf64 examples/numbers_2.asm
[CMD]: ld -o numbers_2 examples/numbers_2.o
[CMD]: ./numbers_2
30
```
How'd you do? Let's work through this piece by piece.
```rust
// remember, you work from left to right
|  Stack  | Operation |
+---------+-----------+
| 1       |   push 1  |
| 1 2     |   push 2  |
| 3       |    `+`    |
| 3 3     |   push 3  |
| 3 3 4   |   push 4  |
| 3 3 4 5 |   push 5  |
| 3 3 9   |    `+`    |
| 3 27    |    `*`    |
| 30      |    `+`    |
|         |  println  |
+---------+-----------+
```

</details>

## Next Steps
If needed, take some time to make sure you understand this chapter and why each example program behaves the way it does. The stack is a core language feature which will be used everywhere in the language. Play around with the example program and the concepts introduced in this chapter as needed until you feel comfortable with these semantics.

You may have noticed that these examples started to feel like puzzles, which may be fun to solve once, but isn't fun to have to read or write all the time. Once a project gets bigger, the mental burden of tracking what's on the stack gets harder and harder. In the next chapter, we'll look at creating [Variables](Variables) to reduce that mental burden.