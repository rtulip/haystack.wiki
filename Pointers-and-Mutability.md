In this chapter, we'll look at different types of pointers, and how to implement mutability in `Haystack`

## Strings and the Read (`@`) Operator
When you write `"Hello World"`, the compiler creates a global array of characters, with the value ['H', 'e', 'l', 'l', 'o', ... ]. The compiler then knows to push the size of the string, and a pointer to the start of that global array and casts it to a string.  

The `Str` data type can be found in the prelude under `src/libs/predlude.hay`, and is implemented like this:
```rust
struct Str {
    pub u64  : size
    pub &char: data
}
```

The `&char` type, is an _immutable_ pointer to a character, which can be read from, but __not__ written to. To read from a pointer, you use the `@` operator. You can think of the @ operator as having the following signature: `fn @<T>(&T) -> [T] { ... }`. For example, we can read each character from a string individually like this:

```rust
fn main() {
    "Hello World" as [s]
    0 while dup s::size < {
        as [i]
        s::data i
        ptr+ // ptr+ offsets a pointer by `i`
        @ println
        i 1 +
    } drop
}

// Outputs:
H
e
l
l
o

W
o
r
l
d
```

## Arrays and the Write (`!`) Operator
Arrays are implemented very similarly to the `Str` type. Here's how the `Arr<T>` data type is defined in `src/libs/prelude.hay`:
```rust
struct Arr<T> {
    pub u64: size
    pub *T : data
}
```

Notice here, that `*T` is a _mutable_ pointer to `T`. The only difference between the two types of pointer, is that a mutable pointer can be written to with the `!` operator. You can think of it as having the following signature: `fn !<T>(T *T) { ... }`

This is how the `memset` function is implemented:
```rust
fn memset<T>(T: value Arr<T>: range) {
    0 while dup range::size < {
        as [i]
        value range::data i 
        ptr+_mut // Same as ptr+, but for mutable pointers.
        !
        i 1 +
    } drop
}
```

## Creating Arrays and Pointers
We've seen that string literals will push an `&char` to the stack as part of the `Str` struct, but how else can you create a pointer in `Haystack`? There's three ways:

### Global Variables
`Haystack` allows you to create a zero-initialized global variable with the following syntax:
```rust
var u64: foo
var u64[5]: numbers

fn main() {
    // ... 

    12345 
    foo // pushes a *u64 onto the stack
    !
    foo @ println

    54321 
    numbers // pushes a *Arr<u64> onto the stack
    @ memset

    numbers @ as [nums]

    0 while dup nums::size < {
        as [i]
        i nums Arr.get println
        i 1 +
    } drop
}
```

2. You can also make uninitialized local variables using the same syntax:
```rust
fn example() {
    var Str: bar
    var Str[5]: strings   
    // ... 
} 
```

3. Most commonly, you can take pointers to bound variables:
```rust
fn main() {
    "FizzBuzz" as [s]
    &s @ println
//  ^ pushes an immutable pointer to s on the stack.
}
```

If you want to create a mutable pointer, you must declare the variable to be mutable with the `mut` keyword.
```rust
fn main() {
    // ...
    "FizzBuzz" as [mut msg]
    msg println // prints `FizzBuzz`
    "Hello World" *msg !
    msg println // prints `Hello World`
}
```

## Pointers in Signatures
Functions can use both mutable and immutable pointers in their signatures with the `*T` and `&T` syntax respectively. For example:
```rust
fn takes_mutable_ptr(*u64) { ... }
fn takes_immutable_ptr(&u64) { ... }
```

Additionally, you can declare named inputs to be mutable in exactly the same way
```rust
fn will_mutate_the_input(u64: mut value) { ... }
```

## Next Steps
And that's pointers. The `!` operator is the only way to mutate state, and thus many common data structures, such as Vectors, will use pointers to mutate the state in place.

In the next chapter, we'll look at defining shared behaviour with [Interfaces](Interfaces)