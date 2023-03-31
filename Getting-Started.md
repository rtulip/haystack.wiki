Thanks for wanting to try out `Haystack`!

Getting started is pretty easy if you're on x86-64 Linux, but a little bit harder otherwise. If you're on Windows or MacOS, the easiest way to use `Haystack` is with a virtual machine such as `virtualbox`. There's an [issue](https://github.com/rtulip/haystack/issues/120) for making `Haystack` cross-platform, but that's going to take a little while.

## Dependencies

`Haystack` itself has only 3 dependencies: `rust`, `nasm`, and `ld`.
 * `rust`: Follow the instructions to install rust [here](https://www.rust-lang.org/tools/install).
 * `nasm`: Version `2.13.02` or greater are guaranteed to work. You should be able to install it with `apt`.
 * `ld`: This should be installed with `GNU` on your Linux distribution.

## Install and Build the Project
Clone the `Haystack` repository and set the `rust` compiler to nightly
```bash
git clone https://www.github.com/rtulip/haystack
cd haystack
rustup override set nightly
cargo build --release
```

## Run the Tests
To make sure that `Haystack` works on you're machine, I recommend running the tests.
```bash
# from the haystack/ directory
cargo test --release
```

If any of the tests fail on you're machine, I apologize in advance. Please submit an [issue](https://www.github.com/rtulip/haystack/issues) and provide as much detail as possible about your setup and what tests are failing.

## Next Step
Once the tests are all passing, get ready to start writing your first `Haystack` program!
Next up writing a [Hello World](Hello-World) program.