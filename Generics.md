In the [Loops and Branching](Loops-and-Branching) chapter, you were introduced to two new functions `dup` and `drop`, which copied the top element of the stack and dropped the top element of the stack respectively. Notably, these functions will work for __any__ type. This is done using Generics

## Writing `dup` and `drop`
You can find the implementation of `dup` and `drop` under `src/libs/prelude.hay`, and they (along with everything else in that file) are included in _every_ `Haystack` program.

Let's look at how these functions are implemented:
```
fn drop<T>(T: t) {}
fn dup<T>(T: t) -> [T T] { t t } 
```

The magic sauce that makes these functions work is the generic type parameter `<T>`. The compiler will try and determine what the type `T` is at compile time, and create a copy of the `dup` or `drop` function based on what's on top of stack. This process is called _monomorphization_.

For example
```
fn main() {
   12345 drop         // calls drop where T = u64
   "Hello World" drop // calls drop where T = Str
}
```

## Limitations
Currently, the `Haystack` type checker isn't smart enough to type check generic functions __until__ they are monomorphised. So a type checking error like this, wouldn't be caught until the function is called.
```
fn foo<T>(T: bar) -> [u64] { true }
```

## Generic Data Types
Generics aren't limited to only being used in functions. `Struct`s and `union`s can also be generic. To demonstrate this, put together everything we've learned to write a data type called `Result` which can be used to represent an error. The `Result` type can be in two states:
`Ok`, in which case it contains the success value `T`, or `Err` in which case the result contains the error value `E`.

## The `Result` Type

First, lets define an `enum` to represent the two states.
```
enum ResultTag { Ok Err }
```

Then let's be efficient with space, and create a union to contain either the `Ok` type `T` or the `Err` type `E`:
```
union ResultValue<T E> {
    T: ok
    E: err
}
```

Notice, that the `ResultValue` union is generic over both types `T` and `E`.

Then we can put the `ResultTag` and `ResultValue` together to make the `Result` struct.
```
struct Result<T E> {
    ResultValue<T E>: value
    ResultTag: tag
}
```
Again, the `Result` type is generic over `T` and `E`. Now an instance of the `ResultValue` struct is created which will use the same `T` and `E` types as defined by the `Result` struct.

Next, lets make some constructors for the `Result` type, to make sure that the `tag` lines up with the `value`

```
struct Result<T E> { 
    // ...
impl:
    fn Result.Ok<T E>(T: value) -> [Result<T E>] {
         value cast(ResultValue) ResultTag::Ok cast(Result)
    }
```

This looks pretty good, but before we write something for the `Err` case, lets try to run what we've got so far.
```
fn main() {
    12345 Result.Ok
}
```

We get a compiler error!
```
[examples/generics.hay:18:11] Error: Type Error: Expected to find E in {T: u64}
```

This message is a little cryptic, but it's saying that the function `Result.Ok` is generic over `<T E>`, and it couldn't determine what the type `E` was supposed to be. In instances like this, we need to help the compiler a little and explicitly tell it what `T` and `E` should be.
This is done with whats known as the _turbofish_ syntax.

```
fn main() {
    12345 Result.Ok::<u64 Str> as [ok] 
}
```

Once, the compiler has been given the hint, this is able to work just fine. Now let's write the constructor for the error case:

```
struct Result<T E> {
    // ...
impl:
    // ...
    fn Result.Err<T E>(E) -> [Result<T E>] {
        cast(ResultValue) ResultTag::Err cast(Result)
    }
}

fn main() {
    // ...
    "Uh Oh! Something went wrong!"
    Result.Err::<u64 Str> as [err]
}
```

Finally, lets make some functions to check what state the `Result` is in, and to access the inner `T` or `E` (if the `Result` is in the right state)
```
struct Result<T E> {
    // ...
impl:
    // ... 
    fn Result.is_ok<T E>(Result<T E>: r)  -> [bool] { r::tag ResultTag::Ok == }
    fn Result.is_err<T E>(Result<T E>: r) -> [bool] { r::tag ResultTag::Err == }
    fn Result.unwrap<T E>(Result<T E>: r) -> [T] {
        r Result.is_err if {
            "Tried to unrwap a Result in an Error state. Exiting program" println
            1 exit
        }
        r::value::ok
    }
    fn Result.unwrap_err<T E>(Result<T E>: r) -> [E] {
        r Result.is_ok if {
            "Tried to unrwap_err a Result in an Ok state. Exiting program" println
            1 exit
        }
        r::value::err
    }
}
```

Try toying around with these functions in `main`, and see if it behaves how you expect. You can see a full implementation of what we've done here in `examples/generics.hay`.

## Next Steps
Now that we've seen that we can write generic data structures and functions, let's next look at [Pointers and Mutability](Pointers-and-Mutability).
