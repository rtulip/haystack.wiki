Tuples are a means to group data together on the stack _without_ having to define a structure. __Note:__ This is a __very__ new feature which probably has many bugs. If you try using this feature and something doesn't work how you'd expect _please_ create an [issue](https://www.github.com/rtulip/haystack/issues)

## Syntax:
You can create a tuple with the `[...]` syntax:
```
fn main() {
    [1 2 3] println // prints `[1 2 3]`
}
```

Alternately, you can group the top elements of the stack with a `cast` expression, just like a structure.
```
fn main() {
    1 2 3 cast([u64 u64 u64]) println // prints `[1 2 3]`
}
```

## Semantics:
When you create a tuple using the `[...]` syntax, a new sub-stack will be created, and whatever is on the sub-stack by the closing `]` will be the resulting type of the tuple and will be pushed on top of the stack. Tuples can be empty.

Let's look at some examples:

1. Items on the stack before the Tuple expression.
Because a sub-stack is created this example will not compile, since a `u64` that is on the stack is unknown to the tuple expression.
```
fn main() {
    1 [drop]
}
```

2. Operations on the tuple expression sub-stack
All expressions are valid within a tuple expression. So you can call functions, do operations, etc.
```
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
```
fn main() {
    // This is preferable
    []       println // prints `[]`
    // Technically you can do this too.
    cast([]) println // prints `[]` 
}
```

Empty tuples have zero size, and can be a useful marker inside a `union` to represent no data.
```
union Foo {
    [] : bar
    u64: baz
    Str: buzz 
}

fn main() {
    [] cast(Foo) drop
}
```

4. Defining Tuple Types:
You can define tuple types using `[...]` syntax, where `...` is replaced with the types the tuple will contain.

For example:
```
fn foo(u64) -> Opt<[u64 bool]> { ... }
fn bar(u64) -> Result<[char Str [u64 u64]]> { ... }
```

## Next Steps:
That's all the ways you have to define your own types! Next we'll look at defining shared behaviour using [Generics](https://github.com/rtulip/haystack/wiki/Generics)