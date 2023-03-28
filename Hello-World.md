In this section of the tutorial, we'll write a hello world program in `Haystack`.

## Entry Point
Haystack expects to find a `main` function as an entry point, so let's get started there. Create a file called `hello.hay` in the `haystack` directory.

```rust
fn main() {

}
```

The `fn` keyword, which marks the start of the function. The `main` function doesn't take any inputs (noted by the empty `()`). The body of the function is contained within `{` and `}`. The body is empty for now so let's fix that.

## Strings
Like in many other languages, string literals are contained within quotations.
```rust
fn main() {
    "Hello World!"
}
```

We'll talk more about the stack in the next chapter, but for now, note that we don't need to assign the string to a variable. The next thing we need to do is print the string.

## Function calls
Function calls look a bit different in `Haystack`. Arguments are 'passed' using the stack, so you don't need to explicitly pass arguments like in other languages. Instead, you can just write the function name and it will get called. 

### The Standard Library
The `Haystack` standard library defines many useful functions and data types. The most common of which are included by default. The `print` and `println` functions are defined in the standard library, and will print to top element of the stack (in this case a string). `println` adds a newline automatically.  

## Hello World
After, adding the `println` call, we can compile and run the program to see the results:
```rust
fn main() {
    "Hello World!" println
}
```

To compile the program run the following command from the `haystack/` directory: 
```bash 
# `cargo r --release` runs the compiler
# `-- hello.hay` tells the compiler the path of the file to compile.
# `-r` tells the compiler to run the program if it compiled.
cargo r --release -- hello.hay -r
```

You should see the following output:
```
[CMD]: nasm -felf64 examples/hello.asm
[CMD]: ld -o hello examples/hello.o
[CMD]: ./hello
Hello World!
```

And with that, you've run your first `Haystack` program. This example (and all others in the tutorial) can be found in the `examples/` folder. You can always refer back to them if something isn't clear.

## Next Steps
Next, we'll look at what being a 'stack-based' language means and how the stack works.
[Using the Stack](Using-the-Stack)