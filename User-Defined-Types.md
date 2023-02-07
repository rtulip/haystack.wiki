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
    "first:  " print pair Pair.first println
    "second: " print pair Pair.second println
    pair Pair.split
    "second: " print println
    "first:  " print println
}
```
Which now compiles and outputs:
```
first:  1
second: 2
second: 2
first:  1
```

## Enumerations
`Haystack` has _very_ basic support for `enum`s. You can create an `enum` like so:
```
enum Colour {
    Red
    Green
    Blue
}
```

You can then create an instance of an `enum` with the `::` syntax again. The only operation you can do is compare them with either `==` or `!=`.
```
fn main() { 
    // ...
    "Red and green the same colour: " print
    Colour::Red Colour::Green == println
}
```

## Unions
`Union`s allow for different pieces of data to be stored in the same type. The total size of the `union` is the size of the largest type within the union. For example:

```
union StrOrU64 {
    u64: number
    Str: string
}
```

Unlike with `struct`s, each member of the `union` is _public_ by default, and you cannot have an `impl` block. Similar to `struct`s you can construct and access a union in the same ways.
```
fn main() {
    // ...
    "Hello World" cast(StrOrU64) as [str_union]
    12345         cast(StrOrU64) as [num_union]
    str_union::string println // prints "Hello World"
    str_union::number println // prints 11   - this is undefined behaviour
    num_union::string println // prints `\n` - This is undefined behaviour
    num_union::number println // prints 12345
}
```

`Union`s are best used in combination with `enum`s to track which state the union was defined in.

## Next steps
That's all the ways you have to define your own types! Sometimes you don't want to have to create a structure to group data together. Next we'll look at creating [Tuples](Tuples)


