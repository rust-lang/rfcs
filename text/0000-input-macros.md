- Feature Name: input_macros
- Start Date: 2025-04-19
- RFC PR: [rust-lang/rfcs#3799](https://github.com/rust-lang/rfcs/pull/3799)
- Rust Issue: [rust-lang/rust#0000](https://github.com/rust-lang/rust/issues/0000)

# Summary
[summary]: #summary

This RFC proposes the addition of macros or some functions that can be used to 
read input from the user in a more ergonomic way, similar to the 
[Input built-in function in Python](https://peps.python.org/pep-3111/). 

With this initiative, we can build a small interactive programs that reads input 
from standard input and writes output to standard output. This is 
well-established as a simple and fun way of learning and teaching Rust as a 
new programming language. 

Add two prompt macros, `input!` and `inputln!`, to the standard library. They
print a formatted prompt and then read and parse one line from standard input
using [`std::io::parse_line`][parse_line].

```rust
let name: String = input!("Please enter your name: ")?;
let age: u8 = input!("Hi {name}! How old are you? ")?;
let color: String = inputln!("What's your favorite color, {name}?")?;

// --- Another way to use the macro ---

struct Price {
    currency: String,
    amount: f64,
}

impl FromStr for Price {
    type Err = String;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let parts: Vec<&str> = s.split_whitespace().collect();
        if parts.len() != 2 {
            return Err("String must have two parts".to_string());
        }
        let currency = parts[0].to_string();
        let amount = match parts[1].parse() {
            Ok(value) => value,
            Err(_) => {
              return Err("The amount should be a valid number".to_string())
            },
        };
        Ok(Price { currency, amount })
    }
}

let price: Price = input!("Please enter a price: ")?;
        // It will be parsed using parse_line(), provided 
        // that the type implements FromStr
```

`input!(...)` is `print!(...)` followed by `std::io::parse_line()`.
`inputln!(...)` is `println!(...)` followed by `std::io::parse_line()`. Reading,
flushing, trimming, parsing and the error type (`ParseLineError`) all come from
`parse_line`. This RFC only adds the formatted prompt on top.

[parse_line]: https://github.com/rust-lang/rust/issues/167647

# Background
[background]: #background

An earlier version of this RFC proposed both the reading/parsing logic and the
macros, with its own `InputError` type, a `read_input_from` helper and a
`try_input!` macro. Since then, the reading part has been settled separately:

- [rust-lang/libs-team#970](https://github.com/rust-lang/libs-team/issues/970)
  (accepted by libs-api) adds `std::io::parse_line` and `ParseLineError`.
  Tracking issue: [rust-lang/rust#167647](https://github.com/rust-lang/rust/issues/167647),
  implementation: [rust-lang/rust#167662](https://github.com/rust-lang/rust/pull/167662).
- [rust-lang/libs-team#979](https://github.com/rust-lang/libs-team/issues/979)
  proposes `BufRead::parse_line` and `BufRead::parse_lines` for other readers and
  for reading until end of input.

The API accepted in [rust-lang/libs-team#970](https://github.com/rust-lang/libs-team/issues/970) is:

```rust
// in std::io
pub fn parse_line<T: FromStr>() -> Result<T, ParseLineError<T::Err>>;

#[derive(Debug)]
pub enum ParseLineError<E> {
    Io(io::Error),
    Parse(E),
    Eof,
}

impl<E: fmt::Display> fmt::Display for ParseLineError<E>;
// `source()` returns the inner `io::Error` for `Io`
impl<E: fmt::Display + fmt::Debug> Error for ParseLineError<E>;

// Io stays as it is, Parse becomes InvalidData, Eof becomes UnexpectedEof
impl<E> From<ParseLineError<E>> for io::Error
where
    E: Into<Box<dyn Error + Send + Sync>>;
```

As implemented in [rust-lang/rust#167662](https://github.com/rust-lang/rust/pull/167662), `parse_line`:

- flushes stdout, so text from `print!` shows up before the read,
- reads one line from stdin, parsing it straight from the stdin buffer when the
  whole line is already there, and falling back to `read_line` otherwise,
- trims it with `str::trim` (both ends, all whitespace, including `\n` and
  `\r\n`) and parses it once with `FromStr`, so `" 42 "` reads as `42` and
  `"  Bob  "` as a `String` reads as `"Bob"`,
- reports end of input only as `ParseLineError::Eof`, never as `Io`,
- consumes the line even when parsing fails, so the next call reads the next
  line,
- reports a line that is not valid UTF-8 as `Io` with kind `InvalidData`, like
  `read_line`.

This RFC is therefore reduced to the part that `parse_line` does not cover:
showing a formatted prompt.

# Motivation
[motivation]: #motivation

The motivation for an easy way to read input in general is covered in
[libs-team#970](https://github.com/rust-lang/libs-team/issues/970): beginners
meet buffers, `read_line`, `trim`, `parse` and flushing in chapter 2 of the Book,
and real projects (`x setup` in rust-lang/rust, rustup, `cargo-credential`,
Cloudflare's wrangler) carry their own copies of the same helper.

With `parse_line`, reading a value becomes:

```rust
print!("Guess a number: ");
let guess: u32 = std::io::parse_line()?;
```

This RFC is about the prompt. Almost every interactive read is preceded by a
prompt, and that prompt is often formatted with values the program already has:

```rust
print!("{player}, you have {hp} HP. Attack or flee? ");
let action: Action = std::io::parse_line()?;
```

Text games, quizzes, small CLIs and exercises at the end of a "learn
`$LANGUAGE`" guide all look like this. With the macros:

```rust
let action: Action = input!("{player}, you have {hp} HP. Attack or flee? ")?;
```

This functionality is highly requested by the community, we can find as 
evidenced a [PR in Rust](https://github.com/rust-lang/rust/pull/75435) with 
many comments and a lot of discussion about this topic. We can also find
other [RFC](https://github.com/rust-lang/rfcs/pull/3183), 
[another RFC](https://github.com/rust-lang/rfcs/pull/3196) and
many issues in the Rust repository that discuss this topic.
In addition, this is not a new idea, as we can find similar topics in 
[internal.rust-lang discussions](https://internals.rust-lang.org/t/pre-rfc-input-macro/527).

This RFC aims to provide a solution to this problem. 

Like many others, I would like to have a simple way to read input from the user
without having to deal with the complexities of the standard library. 

This RFC proposes to allow us a more graceful introduction to Rust, not only a 
utility function. It aims to make the language more approachable and
friendly for new users of the language.

The idea behind creating a new macro comes from these discussions.
In many of these discussions, examples are shown of possible implementations, but
most of them use macros to implement this functionality.
The idea could be implemented as a function, too, actually [an old poll](https://strawpoll.com/zxds5jye6/results)
shows that the majority wants the feature, the specific implementation is less 
important.
The implementation of this RFC is a macro, but it could be changed to a function
if the community prefers that way or we could have both options.

This poll was mentioned in [this comment](https://github.com/rust-lang/rfcs/pull/3183#issuecomment-979421461)
on a previous RFC. (Thanks to [undersquire](https://github.com/undersquire))

Besides, the idea of this implementation is solve too the problem of parsing 
some types for example in other languages we have functions like `nextInt()` in 
Java which is a function that reads an integer from the input stream and returns 
it. We don't have this in Rust, we have to use the `read_line` function and then 
trim the string and parse it into the type that we want. 
And this is a very common use case, we sometime read a string from the input
but we want to parse it into a number or a struct.

Other languages give the read call an optional prompt for the same reason:
Python's `input(prompt)`, Java's `IO.readln(prompt)` (added to make Java easier
to learn), JavaScript's `prompt(message)`. Having `input!` take the same
arguments as `print!` keeps the prompt and the read on one line and lets
newcomers think of it as "`print!`, but it also reads the answer".

# Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

`input!` works like `print!`, then waits for the user to type a line and parses
it into the type you ask for:

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let name: String = input!("What's your name? ")?;
    let age: u8 = input!("How old are you, {name}? ")?;
    println!("{name} will be {} next year", age + 1);
    Ok(())
}
```

- The type comes from the variable you assign to. Anything that implements
  `FromStr` works, including your own types.
- The line is trimmed at both ends before parsing, so `" 42 \n"` reads as `42`
  and `"  Bob  "` reads as `"Bob"`.
- The prompt is shown immediately, there is no need to flush stdout by hand.
- The result is a `Result<T, ParseLineError<T::Err>>`:
  - `ParseLineError::Parse(e)` if the text can't be parsed into `T`
    (the line is still consumed),
  - `ParseLineError::Eof` if there is no more input (for example Ctrl-D),
  - `ParseLineError::Io(e)` for any other I/O error, including a line that is
    not valid UTF-8.

`inputln!` is the same, but the prompt goes on its own line, like `println!`:

```rust
let color: String = inputln!("What's your favorite color?")?;
// What's your favorite color?
// > (user types here)
```

When there is no prompt, call `std::io::parse_line()` directly.

Because `Eof` is its own variant, a loop can stop cleanly on end of input with a
single match arm:

```rust
use std::io::ParseLineError;

let mut sum = 0.0;
loop {
    let price: Result<f64, _> = input!("Price (Ctrl-D to finish): ");
    match price {
        Ok(price) => sum += price,
        Err(ParseLineError::Eof) => break,
        Err(ParseLineError::Parse(e)) => println!("Not a number: {e}"),
        Err(e) => return Err(e.into()),
    }
}
println!("Total: {sum}");
```

The guessing game in chapter 2 of the Book would go from:

```rust
println!("Please input your guess.");

let mut guess = String::new();

io::stdin()
    .read_line(&mut guess)
    .expect("Failed to read line");

let guess: u32 = guess.trim().parse().expect("Please type a number!");
```

to:

```rust
let guess: u32 = inputln!("Please input your guess.").expect("Please type a number!");
```

# Reference-level explanation
[reference-level-explanation]: #reference-level-explanation

Both macros are exported from `std` like `print!` and `println!`, and are
available without imports.

```rust
#[macro_export]
#[allow_internal_unstable(print_internals)]
macro_rules! input {
    () => {
        $crate::io::parse_line()
    };
    ($($arg:tt)*) => {{
        $crate::io::_print($crate::format_args!($($arg)*));
        $crate::io::parse_line()
    }};
}

#[macro_export]
#[allow_internal_unstable(print_internals, format_args_nl)]
macro_rules! inputln {
    () => {{
        $crate::print!("\n");
        $crate::io::parse_line()
    }};
    ($($arg:tt)*) => {{
        $crate::io::_print($crate::format_args_nl!($($arg)*));
        $crate::io::parse_line()
    }};
}
```

Semantics:

- The prompt is written exactly as `print!` / `println!` would write it, with the
  same formatting syntax and the same behavior on write failure.
- Everything after the prompt is `std::io::parse_line()`: flushing stdout,
  reading one line from the global `Stdin` buffer, trimming, parsing with
  `FromStr`, and returning `ParseLineError` on failure. Any future change to
  `parse_line` (for example the trimming rule) applies to the macros too.
- The return type is `Result<T, ParseLineError<<T as FromStr>::Err>>`, with `T`
  inferred from the context.
- Like `parse_line`, the macros lock stdin for the read, and stdin stays locked
  while `T::from_str` runs. Calling them while the current thread holds a
  `StdinLock` won't return (it may deadlock or panic); use `BufRead::parse_line`
  on the lock instead
  ([libs-team#979](https://github.com/rust-lang/libs-team/issues/979)).
- Reads go through the shared `Stdin` buffer, so input typed ahead of a prompt
  is not lost between calls.
- As with `read_line`, there is no limit on line length.

[Phosphorus-M/input-lib](https://github.com/Phosphorus-M/input-lib) implements
these macros exactly as described here, on top of a copy of `parse_line` and
`ParseLineError`, so they can be tried on stable Rust:

```sh
cargo add input-lib
```

[bazylhorsey/prompt-rust](https://github.com/bazylhorsey/prompt-rust)
([crates.io](https://crates.io/crates/prompt-rust)), the crate `parse_line` came
from, also provides prompt macros.

# Drawbacks
[drawbacks]: #drawbacks

- Two more macros in the prelude, for something that is two lines without them.
- `input!("...")` hides that a flush and a read happen, which may surprise
  people later when they switch to `Stdin::read_line` and the prompt stops
  showing up before the read.
- A write failure on the prompt panics (like `print!`) instead of returning
  `ParseLineError::Io`. See [unresolved questions](#unresolved-questions).

# Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

## Why a macro?

The only reason for a macro is the formatted prompt. Reading and parsing is a
plain function (`parse_line`). Accepting `print!`-style arguments without an
allocation or `format_args!` at the call site is something only a macro can do
in Rust today. Alternatives:

- `parse_line_with_prompt(prompt: &str)`: forces `&format!(...)` for any
  dynamic prompt, and is not shorter than `print!` + `parse_line()`.
- `parse_line_with_prompt(format_args!(...))`: works, but is more noise than the
  two-line version it replaces.
- No prompt support at all, only `parse_line`: this is a valid outcome. This RFC
  argues the prompt is common enough to deserve sugar.

## "Prompt and input are separate concerns"

They stay separate. `print!` prints, `parse_line` reads, and both are usable on
their own. `input!` is only shorthand for using them together. Because the
expansion is literally `print!` + `parse_line()`, there is nothing new to learn
about either one.

## Why drop `try_input!`?

The earlier version had `try_input!`, returning `Result<Option<T>, _>` so EOF
could be handled as `None`. With `ParseLineError::Eof` being its own variant,
matching on EOF is already a single arm. Reading until end of input is covered
by `BufRead::parse_lines`
([libs-team#979](https://github.com/rust-lang/libs-team/issues/979)), which
stops at EOF instead of yielding an error.

## Why not a dedicated input trait instead of `FromStr`?

`parse_line` already settled on `FromStr`, and the macros follow it. Parsing
collections, tuples or structured input (`scan!`-style `"{x}, {y}"`) needs its
own design and is out of scope. The common competitive-programming formats can
be handled with what exists: one value per line works directly; several values
per line can be read as a `String` and split; for an array length followed by
the elements on the next line, the length can simply be ignored:

```rust
let _len: usize = input!()?;
let line: String = input!()?;
let items: Vec<u32> = line
    .split_whitespace()
    .map(str::parse)
    .collect::<Result<_, _>>()?;
```

## Why not ship it as a crate?

It has been: [prompt-rust](https://crates.io/crates/prompt-rust),
[input-lib](https://github.com/Phosphorus-M/input-lib) and
[input-macro](https://github.com/sunsetkookaburra/input-macro) implement these
macros, and [text_io](https://crates.io/crates/text_io),
[promptly](https://crates.io/crates/promptly) and
[read_input](https://crates.io/crates/read_input) cover similar ground. The
point of putting it in `std` is the same as for `parse_line`: beginners should
not have to pick a crate in chapter 2 of the Book.

## Unbounded input

The macros read a line the same way `read_line` does, with no size limit. They
target interactive programs. Programs that read untrusted input should use
`BufRead` with `take` or similar.

## What is the impact of not doing this?

`parse_line` is useful on its own and lands regardless. Without this RFC,
prompting stays two lines: `print!(...)` then `parse_line()`. That is
acceptable, but every interactive example in docs and tutorials will repeat the
pair.

This proposal was presented at a
[Rust Argentina meetup](https://rust-lang.ar/p/2025-april/)
([recording, in Spanish](https://youtu.be/CjZq93pzOkA?t=4080)). Attendees new to
Rust, mostly coming from Node.js, Python and Go, found the current way of
reading input hard to follow and liked the idea of a prompt macro.

# Prior art
[prior-art]: #prior-art

Other languages:

- Python's `input(prompt)` prints the prompt, returns the line without the
  newline, and raises `EOFError` on EOF.
- Java's `IO.readln(prompt)` / `Console.readln(prompt)` print the prompt and
  return the line, or `null` on EOF.
- Ruby's `gets` returns `nil` on EOF. There is no built-in prompt argument.
- C#'s `Console.ReadLine()` returns `null` on EOF. There is no prompt argument.
- Go's `bufio.Reader.ReadString` returns an error on EOF and does not trim, while
  `bufio.Scanner` trims and stops at EOF.
- JavaScript's `prompt(message)` in browsers shows a dialog and returns `null` if
  cancelled ([spec](https://html.spec.whatwg.org/multipage/timers-and-user-prompts.html#dom-prompt-dev)).

Rust crates:

- [prompt-rust](https://github.com/bazylhorsey/prompt-rust), the base of
  libs-team#970 and the macros in this RFC.
- [input-lib](https://github.com/Phosphorus-M/input-lib), the implementation of
  this RFC.
- [input-macro](https://github.com/sunsetkookaburra/input-macro)
- [text_io](https://crates.io/crates/text_io),
  [promptly](https://crates.io/crates/promptly),
  [read_input](https://crates.io/crates/read_input),
  [prompted](https://github.com/BartMassey/prompted)
- Structured input: [scan-rules](https://github.com/DanielKeep/rust-scan-rules),
  [scanf](https://github.com/jhg/scanf-rs),
  [scan_fmt](https://github.com/wlentz/scan_fmt),
  [rust-si](https://github.com/oli-obk/rust-si)

Previous proposals:

- [rfcs#67](https://github.com/rust-lang/rfcs/pull/67) (2014), `scan!` and `scanln!`
- [Pre-RFC: input macro](https://internals.rust-lang.org/t/pre-rfc-input-macro/527)
- [rust#75435](https://github.com/rust-lang/rust/pull/75435) (2020), `std::io::input`
- [rfcs#3183](https://github.com/rust-lang/rfcs/pull/3183) (2021), Console Input Simplified
- [rfcs#3196](https://github.com/rust-lang/rfcs/pull/3196) (2021), `std::io::inputln()`
- [libs-team#207](https://github.com/rust-lang/libs-team/issues/207) (2023), `Stdin::parse_line`
- [libs-team#970](https://github.com/rust-lang/libs-team/issues/970) (2026), `std::io::parse_line` (accepted)
- [libs-team#979](https://github.com/rust-lang/libs-team/issues/979) (2026), `BufRead::parse_line` and `parse_lines`

# Unresolved questions
[unresolved-questions]: #unresolved-questions

- Should a failure to write the prompt panic like `print!`, or be returned as
  `ParseLineError::Io`? Returning it would need a different expansion than
  `print!`, and `println!` itself panics on a broken pipe.
- Should `input!()` with no arguments be accepted, given that it is just
  `parse_line()`? Accepting it mirrors `println!()`, rejecting it leaves one
  way to read without a prompt.
- Naming: `input!` / `inputln!`, or something closer to `parse_line` such as
  `prompt!` / `promptln!`? Is it clear enough that the `ln` in `inputln!`
  applies to the prompt and not to the input?
- The trimming rule is still an open question in the `parse_line` tracking
  issue. [rust-lang/rust#167662](https://github.com/rust-lang/rust/pull/167662) 
  uses `str::trim`, which drops spaces at the edges of a
  `String` and makes a lone space unreadable as a `char`. The alternative is to
  strip only the line ending.

# Future possibilities
[future-possibilities]: #future-possibilities

- Chapter 2 of the Book could use `inputln!` or `parse_line`, and introduce
  `String` buffers, borrowing and `read_line` later.
- An `einput!` variant writing the prompt to stderr, for programs whose stdout
  is piped.
- Structured input (`scan!`) and `FromStr`-like parsing for tuples and
  collections, each in its own RFC.

Once this RFC is implemented:

* The Chapter 2 of the Rust book could be simplified
to introduce mutability and borrowing in a more gentle manner.

In the current version of the book, the code looks like this:
```rust
let mut guess = String::new();

io::stdin()
    .read_line(&mut guess)
    .expect("Failed to read line");

let guess: u32 = guess.trim().parse().expect("Please type a number!");

println!("You guessed: {guess}");
```

With the new macros, it could be simplified to:  

```rust
let guess: u8 = input!().expect("Please type a number!");
println!("You guessed: {guess}");
```

* Clippy might also introduce a lint to tell users to avoid unnecessary
allocations due to repeated `inputln()` calls and suggest
`std::io::Stdin::read_line` instead.

With this addition Rust might lend itself more towards being the first
programming language for students.
