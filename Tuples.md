Tuples are a means to group data together on the stack _without_ having to define a structure. __Note:__ This is a __very__ new feature which probably has many bugs. If you try using this feature and something doesn't work how you'd expect _please_ create an [issue](https://www.github.com/rtulip/haystack/issues)

## Syntax:
You can create a tuple with the `[...]` syntax:
```rust
fn main() {
    [1 2 3] println // prints `[1 2 3]`
}
```

Alternately, you can group the top elements of the stack with a `cast` expression, just like a structure.
```rust
fn main() {
    1 2 3 cast([u64 u64 u64]) println // prints `[1 2 3]`
}
```

## Semantics:
When you create a tuple using the `[...]` syntax, a new sub-stack will be created, and whatever is on the sub-stack by the closing `]` will be the resulting type of the tuple and will be pushed on top of the stack. Tuples can be empty.

Let's look at some examples:

1. Items on the stack before the Tuple expression.

Elements on the stack before the starting `[` of a Tuple expression __cannot__ be accessed. Because a sub-stack is created this example will not compile, since a `u64` that is on the stack is unknown to the Tuple expression.
```rust
fn main() {
    1 [drop]
}
```

2. Operations on the tuple expression sub-stack

All expressions are valid within a tuple expression. So you can call functions, have loops, etc.
```rust
fn main() {
    [
        "This is inside a tuple!" println
        1 2 +
    ] println
}
// Outputs:
This is inside a tuple!
[3]
```

3. The Empty Tuple:

You can create an empty tuple like this:
```rust
fn main() {
    // This is preferable
    []       println // prints `[]`
    // Technically you can do this too.
    cast([]) println // prints `[]` 
}
```

Empty tuples have zero size.

4. Tuples as types Types:

You can define tuple types using `[...]` syntax, where `...` is replaced with the types the tuple will contain.

For example:
```rust
fn foo(u64) -> Option<[u64 bool]> { ... }
fn bar(u64) -> Result<[char Str [u64 u64]]> { ... }
```

## The `unpack` Expression.
Given a tuple on top the stack, you may simply want to split it apart and turn it back into all it's inner values. This can easily be done with the `unpack` keyword.

```rust
fn main() {
    [1 2 3] unpack
    println // prints 3
    println // prints 2
    println // prints 1
}
```

## Accessing Tuple Members
If a tuple is bound in an `as` expression, then you can access it's members with `::` and the zero-based index of the member:
```rust
fn main() {
    [1 true "Three"] as [tuple]
    tuple::0 println // prints 1
    tuple::1 println // prints true
    tuple::2 println // prints Three
}
```

## Destructuring Tuples in `as` expressions.
Sometimes you want to assign a name to each element in the tuple when using an `as` expression. You can do this by adding an extra set of brackets for the Tuple type.

```rust
fn main() {
    0 [1 2] 3 as [zero [one two] three]
    //                 ^~~~~~~~^ Extra braces for the tuple to destructure
    zero  println // prints 0
    one   println // prints 1
    two   println // prints 2
    three println // prints 3
}
```

## Named Tuples
Sometimes it's useful to temporarily assign an identifier to each member of a tuple _without_ unpacking or destructuring it. For example, we may want to represent a `Point` as a `[u64 u64]`, but we want to clearly indicate that the first element is the `x` component and the second is the `y`. We can do this by using a `Named Tuple`. These are semantically equivalent to tuples, and type check the same as a normal tuple (so long as all the member types match), but can be accessed using your custom identifiers. For example:
```rust
fn Point.move_x({u64: x u64: y}: point u64: delta) -> [u64 u64] {
    //          ~~~~~~~~~~~~~~~ Named Tuples are defined just like a Struct, but without a name.
    [point::x delta + point::y]
    //      ^ Notice that we can use our own identifiers here rather than an index.
}

fn main() {
    [3 5] 7 Point.move_x // Note: we don't need to do any cast for `Point.move_x`
    println // prints [10 5]
}
``` 

This is mostly useful for `enum-structs`, as it lets you define an anonymous structure which can be used as one of the variants.

## Next Steps:
That's all the ways you have to define your own types! Next we'll look at defining shared behaviour using [Generics](https://github.com/rtulip/haystack/wiki/Generics)