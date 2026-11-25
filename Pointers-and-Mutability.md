In this chapter, we'll look at different types of pointers, and how to implement mutability in `Haystack`

## Strings and the Read (`|>`) Operator
When you write `"Hello World"`, the compiler creates a global array of characters, with the value ['H', 'e', 'l', 'l', 'o', ... ]. The compiler then knows to push the size of the string, and a pointer to the start of that global array and casts it to a string.  

The `Str` data type can be found in the prelude under `src/libs/predlude.hay`, and is implemented like this:
```rust
struct Str {
    &char: data
    u64: len
}
```

The `&char` type, is an _immutable_ pointer to a character, which can be read from, but __not__ written to. To read from a pointer, you use the `|>` operator. You can think of the `|>` operator as having the following signature: `fn ptr_read<T>(&T) -> [T] |>`. For example, we can read each character from a string individually like this:

```rust
fn main() {
    "Hello World" as [s]
    0 while dup s->len < do {
        as [i]
        s->data i + |> println
        i 1 +
    } 
    drop
}
```
```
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

## The Write (`|<`) Operator
We can define an "array" type like so
```rust
struct Array<T> {
    u64: len
    &mut.T : data
}
```

Notice here, that `&mut.T` is a _mutable_ pointer to `T`. The only difference between the two types of pointer, is that a mutable pointer can be written to with the `|<` operator. You can think of it as having the following signature: `fn ptr_write<T>(T &mut.T) |<`

We can then define an `Array.memset` function like so:
```rust
fn Array.memset<T>(T: value Array<T>: range) {
    
    0 while dup range->len < do {
        as [i] 
        value (range->data i +) |<
        i 1 + 
    } drop

}
```

## Creating Arrays and Pointers
We've seen that string literals will push an `&char` to the stack as part of the `Str` struct, but how else can you create a pointer in `Haystack`? There's three ways:

3. Most commonly, you can take pointers to bound variables:
```rust
fn main() {
    // ... 

    &s |> println
    1 &mut.s #Array pack as [arr]

}
```

## Pointers in Signatures
Functions can use both mutable and immutable pointers in their signatures with the `&mut.T` and `&T` syntax respectively. For example:
```rust
fn takes_mutable_ptr(&mut.u64) { ... }
fn takes_immutable_ptr(&u64) { ... }
```

## Nested pointers.
You can take pointers to pointers. To make it a bit easier to parse at a glance, you can optionally represent `&T` as `&.T`.

e.g.
```
fn foo(&.&mut.&.&mut.&.T) { ... }
```

So this is a, *deep breath*, pointer to a mutable pointer to a pointer to a mutable pointer to a pointer to T (*exhale*).


## Next Steps
And that's pointers. The `|>` operator is the only way to mutate state, and thus many common data structures, such as Vectors, will use pointers to mutate the state in place.

In the next chapter, we'll look at defining shared behaviour with [Interfaces](Interfaces)