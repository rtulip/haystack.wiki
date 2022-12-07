Similar to `c`, `Haystack` is not an object oriented language, but it lets you group data together as `struct`s, `enum`s, and `union`s.

## Structures
You can define a structure at the top level of a program, like so:
```
struct Pair {
    u64: first
    u64: second
}
```

Just like in function signatures, the type comes before the identifier. Unlike in function signatures, the identifiers are _mandatory_.

### Creating and Using Structs
The `cast` keyword allows you to group data on top of the stack into a struct (or union)
```
fn main() {
    1 2 cast(Pair) as [pair]
}
```

Struct members can be accessed using the `::` like so:
```
fn main() {
    1 2 cast(Pair) as [pair]
    pair::first  println
    pair::second println
}
```

Though, struct members are _private_ by default, so the code as written will not actually compile yet.
```
[examples/user_defined_types.hay:9:5] Error: Type Error: Cannot access struct `Pair` member `first` as it is declared as private.
    [examples/user_defined_types.hay:2:8]: struct `Pair` declared here
```

We can make the members public by adding the `pub` keyword before the types:
```
// Note this isn't actually done inside `examples/user_defined_types.hay`
struct Pair {
    pub u64: first
    pub u64: second
}
```

### Accessing Private Members
In order to access a Struct's private members, it has to be done inside an `impl` block within the `struct` definition. Let's keep our `Pair` struct the way it was (with private members), and write functions to de-structure the `Pair` into the `first`, `second` or both.

```
struct Pair {
    u64: first
    u64: second
impl:
    // Can access the private members of `Pair` in functions defined here.
    fn Pair.first(Pair: p)  -> [u64]     { p::first }
    fn Pair.second(Pair: p) -> [u64]     { p::second }
    fn Pair.split(Pair: p)  -> [u64 u64] {
        p::first
        p::second
    }
}
```

__Note:__ There's nothing special about the `Pair.XXX` format here, I've just done it for clarity, that these functions are called on a `Pair`.

Now that we have those functions, we can re-write the `main` function to use them:
```
fn main() {
    1 2 cast(Pair) as [pair]
    pair Pair.first println
    pair Pair.second println
    pair Pair.split
    "second: " print println
    "first:  " print println
}
```