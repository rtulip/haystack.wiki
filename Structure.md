# Project Structure
Every example we've looked at so far can easily be defined in a single file, but when you're making a more complicated program, it's useful to split your work into smaller files to compartmentalize programs into logical units. For example, you'll find that the standard library is split into multiple folders and files.

You can include types and functions from other files by using an `include` statement. This is what a redundant include of the prelude would look like:
```
include "std/prelude.hay"
fn main() { ... }
```

When you `include` a file, each type, function, and global variable will be brought into scope. Each file will only be included once, so there's no issue with including the same file multiple times across different files.