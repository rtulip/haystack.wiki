Interfaces are `Haystack`s way to define share behaviour. __Note:__ This is a __very__ new feature, and could change rapidly, and probably has many bugs. If you try using this feature and something doesn't work how you'd expect _please_ create an [issue](https://www.github.com/rtulip/haystack/issues)

## How Does `print` and `println` work?
In the tutorial, we've used the `print` and `println` functions many times, but I hope you've noticed something odd. When we talked about [Generics](Generics), that just let us abstract over the type being used as input, but the behaviour was always the same. How do the `print` functions know how to print the different types?

This is what `Interfaces` are for. They allow you to describe common behaviour, and then implement that behaviour for different types.

## The `Print` Interface.
This is what the `Print` interface looks like in `std/fmt/print.hay`
```rust
interface Print<T> {
    fn print(T)
    fn println(T) { print "\n" print }
}
```

Interfaces are _always_ generic over at least one type, and then provide a list of functions which have to be defined. Default implementations can be defined in the interface, to make implementing the `interface` easier. In this example, the `println` function is defined by using the `print` function, and doesn't need to be implemented, unless that's desirable.

## Implementing Interfaces
You can implement an interface for a given type like this:
```rust
impl Print<Str> {
    fn print(Str) { ... }
}
```
Here we use the `impl` keyword again followed by the Interface name with the `Str` type as it's parameter. Then the `print` function is implemented taking a `Str` as input (the implementation is left out here for brevity).

## Associated Types
Interfaces are extremely powerful once you realize what you can do with them. Let's say we want to write a generalized `add` function, which takes any two types which can be added, and produces some output. We can write such an interface like this:
```rust
interface Add<A B> {
    type: Output
    fn add(A B) -> [Output]
}
```

Because the output from our `add` function, could be type `A`,`B`, or something else entirely, an _Associated Type_ is used to describe the output type. Just like the `add` function, the `Output` type will need to be defined in the implementation. The `_:` syntax denotes an interfaces associated type(s)

Let's implement the `Add` interface for a few types
```rust
impl Add<u64 u64> {
    u64: Output
    fn add(u64 u64) -> [u64] { + }
}
// u8 is a unsigned byte.
impl Add<u8 u64> {
    u64: Output
    fn add(u8: left u64: right) -> [u64] { left cast(u64) right + }
}
impl Add<u64 u8> {
    u64: Output 
    fn add(u64 u8) -> [u64] { cast(u64) + }
}
```

Then lets add some things together!
```rust
fn main() {
    1   2   add prinln
    1u8 2   add println
    1   2u8 add println
}
```

## Requirements
You can use interfaces to define requirements. For example:
```rust
fn will_print<T>(T)
requires: [Print<T>] { ... }
```

In this case, it will only accept a type `T` as input, if `Print<T>` is implemented for the monomorphized type `T`.
```rust
struct Foo { u64: bar}
fn main() {
   12345 will_print       // this is ok
   1 cast(Foo) will_print // err Print<Foo> is not implemented
}
```

Similarly, you can put requirements on generic structs:
```rust
struct Bar<T> 
requires: [Add<T T>] { ... }
```

## Blanket implementations
Possibly the most powerful thing you can do with interfaces is implement an interface for all types which meet some constraints. For example, rather than having to implement both `Print<T>` and `Print<&T>` for all types, we can do the following:
```rust
impl<T> Print<&T>
requires: [Print<T>] {
    fn print(&T) { @ print }
}
```
This little piece of code says that for __every__ type which implements `Print`, we automatically get an implementation of print for an immutable pointer to that type.

## Next Steps
That's all I Have in the tutorial so far. There's a little bit more documentation for some [Advanced Features](Advanced-Features) which you can see for including files and pre-declaring types, if you need some more niche features. 

If you want to help build `Haystack` please have a look some [Good First Issues](https://github.com/rtulip/haystack/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) and see if there's anything you'd like to do. 

Otherwise, I encourage you to play around with the language and report any [issues](https://github.com/rtulip/haystack/issues) that you do find, so the language can improve.

Thanks for making it through the Tutorial! Happy Coding!