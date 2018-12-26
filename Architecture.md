# Toolchain
There are two build artifacts from this projects. 

## `llforthc` - Restricted Forth compiler to LLVM IR
`llforthc` is a compiler written in C++ using LLVM API. The purpose of this tool is compile a Forth source code to LLVM IR so that users can compile Forth program to any target powered by LLVM toolchain. Currently, it only emits a text version of LLVM IR.

To make it easy to build the compiler, `llforthc` supports less Forth words than `llforth`. See [Supporting words](https://github.com/riywo/llforth/wiki/Supported-words). Also, it supports labels for `branch` or `0branch`.

`llforthc` expects a source file defines at least one Forth word named `main` which is an entry point of compiled LLVM IR. You can see some examples for `llforthc` in its [test directory](https://github.com/riywo/llforth/tree/master/test/compiler).

## `llforth` - Forth interpreter written in Forth
`llforth` is an interpreter for Forth source code written in Forth. Since it is self-hosted, the implementation of `llforth` is compatible with and compiled by `llforthc`. The source code is [`interpreter.fs`](https://github.com/riywo/llforth/blob/master/interpreter.fs).

Once it is compiled to object file and linked with a few dependencies, it works as a Forth interpreter reading words from stdin or a source file and execute it sequentially.

# Implementation Architectures

## `llforthc`
It uses almost all of functions and variables `static`. To avoid confusion, namespace is used by each component.

### [`core.h`](https://github.com/riywo/llforth/blob/master/core.h)
This provides fundamental variables such as `TheContext` and `Builder`, as well as common types and functions. Giving nice aliases for each LLVM type (`IntType`, `StrType`, etc.) makes it easier to avoid type mismatch.

### [`engine.h`](https://github.com/riywo/llforth/blob/master/engine.h)
This is the heart of LLForth, *inner loop*. It creates `main` function and some basic blocks, then implements `next` basic block to execute following steps:

- Copy `pc` to `w`
- Increment `pc`
- Jump to the next basic block based on `w`

This is happening inside `main` function, so most of words don't need to call other functions, which is called [Threaded Code](https://en.wikipedia.org/wiki/Threaded_code).

The actual implementation of `Jump` depends on other components, so it provides only the interface.

### [`stack.h`](https://github.com/riywo/llforth/blob/master/stack.h)
Since LLVM doesn't have built-in stack, this component provides stack using global memory array and stack pointer. The implementation is naive and we can improve it by using a register for Top Of Stack (TOS) because TOS is accessed by almost all of operations of Forth.

### [`dict.h`](https://github.com/riywo/llforth/blob/master/dict.h)
This is component for dictionary which represents Forth words. Currently we use typed struct for word implementation so that the size of word (actually called `xt`) is static and it is easy to store a memory array.

For colon words, it stores an index on the memory array, which is the starting point of the word's implementation.

### [`words.h`](https://github.com/riywo/llforth/blob/master/words.h)
Now we implement lots of words using LLVM APIs. Most of words are "native" words which don't have colon implementation, instead they have native LLVM implementation and pointing its basic block address. All "native" implementations are inside `main` function, too.

### [`util.h`](https://github.com/riywo/llforth/blob/master/util.h)
This component provides functions other than `main` because some implementations are hard in Threaded code, such as branching, stdio, etc. We add lots of functions and they are used by native words.

### [`lib.h`](https://github.com/riywo/llforth/blob/master/lib.h)
This is a definition of a wrapper class of `lib`. We can split actual implementation from `compiler.cpp`.

### [`compiler.cpp`](https://github.com/riywo/llforth/blob/master/compiler.cpp)
This is the only `cpp` file so far and provides compiler functionality from Forth to LLVM IR.

- Tokenize
    - Read words from `lib` and mark their types
    - Some tokens have a following special token, for example `branch`'s next is its goto label
- Parse
    - Organize a sequence of tokens to word definitions with sequence of codes
    - It also takes care of goto label indexes and map
- Compile
    - Convert each code one by one to Xt and store them to dictionary memory
    - Register the word in the dictionary

## `llforth`
The source code is [interpreter.fs](https://github.com/riywo/llforth/blob/master/interpreter.fs) which contains lots of definitions of colon words as a kind of standard libraries and one `main` word definition for actual interpreter logic.

### `main`
The basic interpreter logic is simple:

- Read word from `lib`
- Find word definition
- Execute the word's xt
- Loop

But, there are some branches, for example:

- If word is not found in the dictionary, it assumes pushing an integer on stack
- If it is defining a new word, the found word is compiled (stored its xt in dictionary memory)
- If it is defining a new word but the found word is marked immediate, it is executed (not compiled)

# Libraries
Since `stdio` depends on system calls which are platform specific, we can't implement it in pure LLVM IR. Also, some primitive functionalities such as converting string to number should be stolen from well-known implementation 
. LLForth uses two libraries for those use cases.

## `lib` - Reading words from stdin
This is an internal library written in Rust for both `llforth` and `llforthc` to read Forth words from stdin.

### Background
The main reason why it uses Rust is license of `readline`. Having `readline`-like features such as history provides better experience for Read-eval-print-loop (REPL), but GNU readline uses GPL. Since LLForth uses MIT license, it needs an alternative.

There are [some implementations](https://github.com/kkawakam/rustyline#similar-projects) in various languages such as C or Go, and Rust. [Rustyline](https://github.com/kkawakam/rustyline) is one of them and has enough features for LLForth. Plus, Rust has rich development toolchain such as `rustup` for environment management, `cargo` for dependency management and authoring package, so it was very easy to on board. In addition, there are bunch of useful packages (called `crates` in Rust) such as [`assert_cmd`](https://crates.io/crates/assert_cmd) for testing CLI tool, [`clap`](https://clap.rs/) for CLI argument parser, as well as [FFI support](https://doc.rust-lang.org/book/ch19-01-unsafe-rust.html#using-extern-functions-to-call-external-code).

### APIs
It supports three C APIs. See also its [implementation](https://github.com/riywo/llforth/blob/master/lib/src/lib.rs) and [C++ wrapper](https://github.com/riywo/llforth/blob/master/lib.h).

- `void* create_reader(int, char**)`
    - Create a `Reader` object in Rust and return its pointer
    - Arguments are expected to be passed through from original arguments of command line
- `int read_word_from_reader(void*, char*, int)`
    - Read one word from the `Reader`, store it in the passed buffer and return the length of the word
    - The word could be a string for `."`
- `void destroy_reader(void*)`
    - Release the `Reader` object pointed by the passed pointer

## `libc` - Fundamental APIs
Since writing results to stdout is obvious, we just need de-fact `libc` library and call `printf()`. Also, LLForth uses some other APIs like `strtoll()` and `strcmp()`, etc. See also [utility functions implementation](https://github.com/riywo/llforth/blob/master/util.h).

# Build
To integrate those toolchain and libraries, LLForth uses CMake and organizes build steps.

## Compile `lib` and test
Using [custom target](https://cmake.org/cmake/help/v3.13/command/add_custom_target.html), it invokes `cargo build` command to build `lib`. In [Cargo.toml](https://github.com/riywo/llforth/blob/master/lib/Cargo.toml), it is declared its crate-type is both for Rust and static library, so it generates `liblib.a`. Since this happens outside CMake, we need to mark it as library and specify its location explicitly.

There is [simple integration tests](https://github.com/riywo/llforth/blob/master/lib/tests/read_word.rs) executed following compile. It uses [an example implementation](https://github.com/riywo/llforth/blob/master/lib/examples/read_word/main.rs) to emulate its real use cases by using its C APIs. (We can change it more realistic to call `liblib.a` from Rust CLI)

## Compile `llforthc` and test
C++ source code for `llforthc` are compiled and generate a Forth compiler. Then, it links with LLVM Core and `lib`.

Now, we can test this compiler is compiling as expected. There are [lots of unit tests](https://github.com/riywo/llforth/tree/master/test/compiler) for `llforhc`. They use `lit` as a test runner and `FileCheck` for inspection. All unit tests are compiled to LLVM IR by `llforthc`, then compiled to object file by `llc` and linked with `lib` by `clang++`. (Note: `lli -extra-archive` doesn't work properly, so we need to use `clang++`)

## Compile `llforth` and test
Finally, [`interpreter.fs`](https://github.com/riywo/llforth/blob/master/interpreter.fs) is compiled by `llforthc` and `llc`, then linked with `lib` by CMake (probably `clang++` will be used).

[Unit tests](https://github.com/riywo/llforth/tree/master/test/interpreter) for `llforth` are under construction.
