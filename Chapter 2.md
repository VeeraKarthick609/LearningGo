← [[Chapter 1]] | [[README]]

# Primitive Types and Declarations

The theme of this chapter is simple: **write code that makes your intentions clear**. Go is opinionated about how you use types and declare variables, and once you understand the *why* behind each choice, the rules start to feel natural rather than annoying.

---

## The Zero Value — No Garbage by Default

Every variable in Go that you declare but don't assign gets a sensible default called the **zero value**. This is not an accident — it's a deliberate design decision that eliminates an entire class of bugs you'd find in C/C++ where uninitialized variables hold whatever junk happened to be in memory.

Each type has its own zero value (we'll call it out as we go through each type).

---

## Literals

A *literal* is when you directly write out a number, character, or string in your code. Go has four common literal kinds (plus a rare fifth for complex numbers).

### i) Integer Literals

Integer literals are base 10 by default, but you can write them in other bases:

| Base | Prefix | Example |
|------|--------|---------|
| Binary (base 2) | `0b` | `0b1010` |
| Octal (base 8) | `0o` | `0o777` |
| Hexadecimal (base 16) | `0x` | `0xFF` |

The prefix letters are case-insensitive (`0B`, `0O`, `0X` all work).

**Underscores for readability:** Go lets you sprinkle `_` inside a literal to make it easier to read. They have no effect on the value.

```go
1_000_000      // one million — much easier to read than 1000000
0b_0001_1111   // binary with nibble grouping
0xFF_EC_D2_8C  // hex with byte grouping
```

Rules: underscores can't be at the start or end, and can't be next to each other. Use them at the thousands place for base-10, or at 1, 2, or 4-byte boundaries for binary/hex.

> Don't use a bare leading `0` (like `0777`) to represent octal — that's the old C-style notation. It's valid Go, but it's confusing. Use `0o777` instead.

### ii) Floating Point Literals

Floats have a decimal point, and optionally an exponent:

```go
3.14
6.03e23      // scientific notation: 6.03 × 10²³
0x1p-2       // hex float: 1 × 2⁻² = 0.25
```

Like integers, you can use `_` for readability. The exponent uses `e` for decimal or `p` for hex floats.

### iii) Rune Literals

Runes represent a single Unicode code point and are wrapped in **single quotes**. Single and double quotes are **not** interchangeable in Go — this trips up people coming from Python or JavaScript.

```go
'a'           // plain character
'\n'          // newline escape
'\t'          // tab escape
'\141'        // octal: 'a'
'\x61'        // 8-bit hex: 'a'
'a'      // 16-bit Unicode: 'a'
'\U00000061'  // 32-bit Unicode: 'a'
```

In practice, stick to single Unicode characters or the common escape sequences (`\n`, `\t`, `\'`, `\"`, `\\`). The hex/octal forms exist but you'll rarely need them outside of networking or low-level code.

### iv) String Literals

Two flavors:

**Interpreted string literal** (double quotes) — the normal kind. Supports escape sequences like `\n` and `\t`.

```go
"Hello, world!\n"
"She said \"hi\""
```

**Raw string literal** (backticks) — everything between the backticks is taken literally. No escape processing. Great for multi-line strings, regex patterns, or JSON templates.

```go
`Hello
world`

`This has a "quote" and a \backslash and newlines, all literal`
```

**Literals are untyped.** This is a subtle but important point: Go is strict about types between variables, but literals float freely. You can assign an integer literal to a `float64` variable, or use the same numeric literal in different numeric expressions. When Go must decide the type, it uses the *default type* — `int` for integer literals, `float64` for floating point, `rune` for rune literals, and `string` for string literals.

---

## Built-In Types

### Booleans

```go
var flag bool          // zero value: false
var isAwesome = true
```

The `bool` type has two values: `true` and `false`. Zero value is `false`.

**Go has no concept of "truthy" values.** You cannot use a number, string, or pointer as a boolean condition — only an actual `bool`. To check if `x` is zero, you must write `x == 0`. To check if a string is empty, you must write `s == ""`. No exceptions.

### Numeric Types

Go has 12 numeric types grouped into three categories. If you're coming from JavaScript with its single `number` type, this will feel like a lot — but most of the time you'll only use a handful.

#### Integer Types

| Signed | Unsigned | Size |
|--------|----------|------|
| `int8` (-128 to 127) | `uint8` (0 to 255) | 1 byte |
| `int16` (-32768 to 32767) | `uint16` (0 to 65535) | 2 bytes |
| `int32` (-2.1B to 2.1B) | `uint32` (0 to 4.3B) | 4 bytes |
| `int64` | `uint64` | 8 bytes |

Zero value for all integer types: `0`.

**Special names you'll actually use:**

- `byte` — alias for `uint8`. Use this when working with raw bytes. You'll almost never write `uint8` in Go code; just say `byte`.
- `int` — on 32-bit machines this is 32-bit, on 64-bit machines it's 64-bit. This platform-specific size means you **cannot** directly mix `int` with `int32` or `int64` without an explicit conversion. Integer literals default to `int`.
- `uint` — unsigned version of `int`, same platform-dependent sizing.
- `rune` — alias for `int32`. Used to represent a Unicode code point. Use `rune` instead of `int32` when your variable represents a character — it signals intent.
- `uintptr` — you'll encounter this in low-level code (Chapter 14). Ignore it for now.

**Which integer type should you use?**

Three simple rules:
1. Working with a binary file format or network protocol that specifies a size? Use the matching type (`int32`, `uint16`, etc.).
2. Writing a library function that should work with any integer? Write two versions — one using `int64`, one using `uint64`.
3. Every other case: just use `int`. Don't overthink it. Reaching for `int32` when you don't need it is premature optimization.

#### Integer Operators

All the usual arithmetic: `+`, `-`, `*`, `/`, `%` (modulo).

Integer division always produces an integer — the fractional part is discarded (truncated toward zero). `5 / 2` is `2`, not `2.5`. If you want `2.5`, you need to convert to float first.

Division by zero causes a **panic** (Go's runtime error mechanism — we'll cover this later). Don't do it.

Compound assignment works as you'd expect: `+=`, `-=`, `*=`, `/=`, `%=`.

Comparison: `==`, `!=`, `>`, `>=`, `<`, `<=`.

Bitwise operators: `<<` (left shift), `>>` (right shift), `&` (AND), `|` (OR), `^` (XOR), `&^` (AND NOT). These also have compound assignment forms: `&=`, `|=`, `^=`, `&^=`, `<<=`, `>>=`.

#### Floating Point Types

| Type | Precision |
|------|-----------|
| `float32` | ~6–7 decimal digits |
| `float64` | ~15–17 decimal digits |

Zero value: `0`.

**Which one to use?** Always `float64` unless you have a specific reason not to. Floating point literals default to `float64`, `float32` only gets 6-7 digits of precision which is often not enough, and memory size difference rarely matters in practice.

**The big warning about floats:** Floating point numbers cannot represent every value exactly. `0.1 + 0.2` is not exactly `0.3`. **Never use floats to represent money.** Use them for things where approximate values are fine: graphics, scientific calculations, simulations.

Floats support all math operators except `%`. Division quirks:
- Non-zero float divided by `0` → `+Inf` or `-Inf`
- `0.0 / 0.0` → `NaN` (Not a Number)

**Don't compare floats with `==`.** Due to floating point imprecision, two values you think are equal might not be. Instead, check if their difference is smaller than some acceptable epsilon:

```go
// Don't do this:
a == b

// Do this instead:
math.Abs(a-b) < 0.0001  // where 0.0001 is your acceptable tolerance
```

#### Complex Types (You'll Probably Never Use These)

Go has first-class `complex64` and `complex128` types built-in. They exist because Ken Thompson (one of Go's creators) thought they'd be useful. They're rarely used. If you need complex numbers, great — they're there. Otherwise, skip ahead.

```go
x := complex(2.5, 3.1)    // creates a complex128
y := complex(10.2, 2)
fmt.Println(x + y)         // (12.7+5.1i)
fmt.Println(real(x))       // 2.5
fmt.Println(imag(x))       // 3.1
```

---

## A Taste of Strings and Runes

Strings in Go are immutable sequences of bytes. Zero value is `""` (empty string). Go strings are fully Unicode-aware.

```go
s1 := "Hello"
s2 := "World"
s3 := s1 + ", " + s2    // concatenation with +
```

Compare with `==`, `!=`, `<`, `>`, `<=`, `>=` — ordering is lexicographic.

**Strings are immutable.** You can reassign a string variable to a new value, but you cannot modify the individual bytes of an existing string.

The `rune` type (`int32` alias) represents a single Unicode code point. Use `rune` when you're dealing with individual characters — it signals "this is a character, not just an arbitrary number."

```go
var myChar rune = 'A'
```

We'll go much deeper into strings in the next chapter — byte indexing, rune iteration, encodings, and the relationship between strings, bytes, and runes.

---

## Explicit Type Conversion

Go does **not** do automatic type promotion. In Python, you can add an `int` and a `float` and Python figures it out. Go refuses:

```go
var x int = 10
var y float64 = 30.2

// This won't compile:
var z float64 = x + y    // ERROR: mismatched types int and float64

// You must be explicit:
var z float64 = float64(x) + y
var d int = x + int(y)    // d = 10 + 30 = 40 (truncates)
```

The syntax is `TypeName(value)`. Even `int` and `int64` need explicit conversion — they're different types as far as Go is concerned.

This strictness extends to booleans: **you cannot convert any other type to bool, even explicitly.** No truthy values. You must use a comparison operator:

```go
x := 5
if x != 0 { ... }  // correct
if x { ... }        // compile error
```

This verbosity is intentional. Go values clarity over convenience. You always know exactly what types you're working with.

---

## `var` vs `:=`

Go has more ways to declare variables than most languages. Each style communicates something different, so use the right one.

**The verbose form — full control:**
```go
var x int = 10
```

**Drop the type when it's obvious from the right side:**
```go
var x = 10      // Go infers int from the literal
```

**Declare with zero value only:**
```go
var x int       // x is 0
```

**Declare multiple variables at once:**
```go
var x, y int = 10, 20
var x, y = 10, "hello"    // different types fine
```

**Declaration list — group related vars:**
```go
var (
    x    int
    y        = 20
    z    int = 30
    d, e     = 40, "hello"
)
```

**The short declaration `:=` — the most common form inside functions:**
```go
x := 10         // same as: var x = 10
x, y := 10, "hello"
```

The `:=` operator can also assign to existing variables, as long as at least one variable on the left is new:
```go
x := 10
x, y := 30, "hello"   // x is reassigned, y is new
```

**Limitation:** `:=` only works inside functions. At package level, you must use `var`.

**When to avoid `:=` and use `var` instead:**

1. When you want the zero value: `var x int` makes it crystal clear that zero is intentional.
2. When the default type of the literal isn't what you want: `var x byte = 20` is cleaner than `x := byte(20)`.
3. When `:=` would shadow a variable you didn't intend to shadow (more on this later).

**Avoid declaring variables outside of functions** (package-level variables). They make data flow hard to trace and lead to subtle bugs. Only use package-level vars if the value is effectively constant.

---

## `const` — Names for Literals

`const` lets you give a name to a value that's fixed at compile time. It looks like `var` but the value can never change:

```go
const x int64 = 10

const (
    idKey   = "id"
    nameKey = "name"
)

const z = 20 * 10    // computed at compile time, z = 200
```

If you try to reassign a const, the compiler rejects it immediately.

**What can be a const?**
- Numeric literals
- `true` and `false`
- Strings
- Runes
- Built-in functions: `complex`, `real`, `imag`, `len`, `cap`
- Expressions using the above

**What cannot be a const?** Anything calculated at runtime — function return values, user input, etc. Go doesn't have immutable variables (like `final` in Java or `const` for objects in JavaScript). `const` is strictly compile-time.

### Typed vs Untyped Constants

**Untyped constant** — works like a literal, can be used with any compatible type:
```go
const x = 10       // untyped

var a int = x      // fine
var b float64 = x  // fine
var c byte = x     // fine
```

**Typed constant** — locked to a specific type:
```go
const typedX int = 10

var a int = typedX      // fine
var b float64 = typedX  // compile error!
```

In general, leave constants untyped unless you specifically need to enforce a type (we'll see this with `iota` enumerations in Chapter 7).

**Fun fact:** Unused `const` values don't cause a compile error. Since constants are computed at compile time with no side effects, the compiler simply doesn't include unused ones in the binary. This is different from unused variables, which *do* cause errors.

---

## Unused Variables — A Compile-Time Error

Go requires that every declared **local** variable is read at least once. This is a compile-time error:

```go
func main() {
    x := 10      // declared but never read
    fmt.Println("hello")
}
// Error: x declared and not used
```

This keeps code clean — if you declared it, you meant to use it. No dead variables accumulating in functions.

The check isn't perfect though. It only ensures a variable is *read* at least once — it won't complain about writes that are never read:

```go
x := 10
x = 20
fmt.Println(x)   // only the final value is used — compiler is OK with this
x = 30           // this write is never read, but compiler doesn't catch it
```

For those cases, `golangci-lint` with the `ineffassign` check is your friend.

**Package-level variables are exempt** — the compiler won't complain about unread package-level vars. Another reason to keep things function-scoped when you can.

---

## Naming Variables and Constants

Go's naming conventions are minimal and practical:

- Names start with a letter or underscore, then can contain letters, digits, underscores
- **Use camelCase**, not snake_case: `indexCounter`, not `index_counter`
- Constants are also camelCase in Go — not `ALL_CAPS` like in many other languages. (The reason: capitalization in Go controls visibility — uppercase means exported/public. Screaming-snake-case constants would all look exported.)

**Inside functions, prefer short names.** The smaller the scope, the shorter the name:
- `i`, `j` for loop indices
- `k`, `v` for key/value in range loops
- `i` for integers, `f` for floats, `b` for booleans
- Single-letter names serve as a complexity signal: if short names make your code hard to follow, your function is doing too much.

**At package level, use descriptive names.** The scope is wider, so readers need more context to understand what a variable represents.

Don't embed type names in variable names (`intCounter`, `stringName`). Go is strongly typed — the compiler tracks the type so you don't have to.

---

## Summary

| Concept | Key Takeaway |
|---------|-------------|
| Zero values | Every uninitialized variable gets a safe default |
| Literals | Untyped by default; use `_` for readability in numbers |
| Integers | Use `int` unless you have a specific reason not to |
| Floats | Use `float64`; never for money or exact decimals |
| Strings | Immutable, Unicode-aware, double-quoted or backtick |
| Type conversion | Always explicit — Go never promotes types automatically |
| `:=` vs `var` | `:=` inside functions; `var` for zero values, package level, or non-default types |
| `const` | Names for compile-time literals; untyped by default |
| Unused variables | Compile error; keep your code clean |
| Naming | camelCase, short in small scopes, descriptive in wide scopes |

---

← [[Chapter 1]] | [[README]]
