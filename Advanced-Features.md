# Project Structure
Every example we've looked at so far can easily be defined in a single file, but when you're making a more complicated program, it's useful to split your work into smaller files to compartmentalize programs into logical units. For example, you'll find that the standard library is split into multiple folders and files.

You can include types and functions from other files by using an `include` statement. This is what a redundant include of the prelude would look like:
```
include "std/prelude.hay"
fn main() { ... }
```

When you `include` a file, each type, function, and global variable will be brought into scope. Each file will only be included once, so there's no issue with including the same file multiple times across different files.

## Pre-Declaring Types.
Sometimes, you'll want to define types which might have circular dependencies, or reference themselves. For example you might want to create a tree data structure.

```
struct Tree<T> {
    T: value
    Vec<*Tree<T>>: leaves
}
```

If we try to compile this as is, you'll get the following error:
```
[examples/advanced_features.hay:5:5] Error: Unrecognized base type: Tree
```

Because `Haystack` doesn't add the `Tree` type into the type system until the entire type is parsed. To support writing such data structures, you can pre-declare the `Tree` type like this:
```
struct Tree<T>:
struct Tree<T> {
    T: value
    Vec<*Tree<T>>: leaves
}
```

There are some rules with pre-declaring types.
1. The type 'kind' must match.
i.e. This will be rejected:
```
struct Foo:
union Foo { ... }
```
2. The number of generic arguments must match.
i.e. This will be rejected:
```
struct Foo<T>:
struct Foo<A B> { ... }
```
3. The pre-declared type __must__ be implemented. If any pre-declarations remain within the type system after parsing, then this will result in an error.

A type __can__ be pre-declared multiple times if needed, so long as each pre-declaration matches.

### Known Issues:
If you define a recursive data structure using type pre-declarations may result in the compiler hanging as it tries to compute the size of type. See the issue [here](https://github.com/rtulip/haystack/issues/153).
