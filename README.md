# C++ Calculator

[![CI](https://github.com/YOUR-USERNAME/cpp-calculator/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR-USERNAME/cpp-calculator/actions)

A command-line calculator written in modern C++17. It parses full mathematical
expressions using a hand-written **recursive-descent parser**, with correct
operator precedence, functions, constants, and clear error messages.

## Features

- Operators: `+ - * / % ^` with parentheses and unary minus
- Functions: `sqrt abs sin cos tan asin acos atan log ln exp floor ceil`
- Constants: `pi`, `e`, and `ans` (the previous result)
- Right-associative exponentiation (`2^3^2 = 512`, `-2^2 = -4`)
- Friendly errors for division by zero, bad syntax, unknown names
- Unit tests and CI on Linux, macOS, and Windows

## Demo

```
> 2 * (3 + 4)^2 - sqrt(16)
= 94
> ans / 4
= 23.5
> sin(pi / 2)
= 1
> 1 / 0
Error: Division by zero
```

## Build & Run

Requires CMake 3.14+ and a C++17 compiler.

```bash
cmake -S . -B build
cmake --build build
./build/calculator
```

## Run Tests

```bash
ctest --test-dir build --output-on-failure
```

## Project Structure

```
include/calc/parser.hpp   Public API: calc::evaluate()
src/parser.cpp            Recursive-descent parser
src/main.cpp              Interactive command-line REPL
tests/test_parser.cpp     Unit tests
CMakeLists.txt            Build configuration
.github/workflows/ci.yml  GitHub Actions CI
```

## How It Works

The grammar, from lowest to highest precedence:

```
expression := term (('+' | '-') term)*
term       := unary (('*' | '/' | '%') unary)*
unary      := ('-' | '+') unary | power
power      := primary ('^' unary)?
primary    := number | name | name '(' expression ')' | '(' expression ')'
```

Each rule is one method in `Parser`, so precedence falls out of the call
structure with no operator tables or shunting-yard needed.

## Ideas for Extension

- User-defined variables (`x = 5`)
- Multi-argument functions (`max`, `min`, `pow`)
- Command history and line editing
- A Qt or web front-end that reuses `calc_core`

## License

MIT
