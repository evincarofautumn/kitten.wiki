I try to uphold the following principles in the design of Kitten.

## Zero-cost abstractions

Abstractions should be no more expensive at runtime than what you would have written by hand. The semantics should strike a balance between expressiveness and ease of efficient implementation on real-world hardware. As a ballpark, a Kitten instruction should compile to 0–3 machine instructions on typical architectures like x86-64. This means:

* Values are unboxed by default. If you want boxing, do it explicitly.

* Types are completely erased before runtime. If you want runtime tags, use an ADT.

* Evaluation is eager and binding is early. If you want deferred evaluation or late binding, use a closure.

* No runtime support should be required beyond libc.

## Avoid runaway syntax

In order to make it easier to produce better error messages, it shouldn’t be possible for syntax to “run away” and consume too much input in the event of a syntax error.

* Text literals (`"…"`) can’t span multiple lines; when multi-line text is desired, the programmer can opt in with paragraph literals (`"""…"""`).

* `-> x, y, z; foo bar` is better than `-> x y z; foo bar` because if the semicolon is omitted, the former will fail immediately (expecting `,`, `;`, or block) while the latter will continue to consume terms until it fails.

* All top-level program elements begin with a keyword and can’t be nested (e.g., a `define` can’t appear in an expression or the body of a `define`) so that an omitted closing curly brace leads to an error as close as possible to where it should have been.

* The layout rule requires indentation to strictly increase, so that this mistake leads to a syntax error immediately after the colon:

  ```
  -> x, y:
  foo bar
  ```

  If non-increasing indentation were allowed, this would consume `foo bar` and fail later with a confusing type error.

## Prefer names over symbols

This is fairly self-explanatory; generally speaking, a person unfamiliar with Kitten should be able to get a general sense of the program’s structure by scanning for keywords, which should be mnemonic. They should also be able to easily search for information on unfamiliar notation. Any abbreviations should be commonly used in programming or natural language.

* `define` is more readable than `:` for word definitions.

* `vocab` is quicker to type and just as explicit as `vocabulary`.

* `Optional<T>`, `Pair<A, B>`, and `Either<A, B>` are clearer and more searchable than `T?`, `A & B`, and `A | B`.

Symbols should be used when they have a strong precedent, e.g., `<…>` for quantifiers, `+`/`-`/`*`/`/`/`%` for arithmetic, and so on. However, false friends should be avoided: `<>` is better than `/=` for inequality, because `/=` is commonly used in imperative languages to denote in-place division, and `<>` is at least somewhat mnemonic (less or greater, but not equal).

## Fall back on C

Most programmers are familiar with the notational conventions of C-family languages (C, C++, C♯, Java, JavaScript). If there’s no clear reason to choose a different syntax, this style should be preferred.

* Comments: `//`, `/* … */`

* Blocks: `{ … }`

* Lists: `[…, …, …]`

* Type parameters: `<…, …, …>`

* Field access: `.label`

## Semantic Syntax

Syntax should respect existing conventions in programming, mathematics, and natural language. It should be easy to type, not employing long chains of distinct symbols or shift characters. It should be easy to type on a US-English or UK-English keyboard layout, and not too difficult to type on other common layouts. So `&&` is fine because it’s just as easy to type `&` twice as it is to type once, but `<&>` is suspect. (It’s fine if libraries want to use such notation; it just shouldn’t be in the common vocabulary.) Things that get a free pass include punctuation marks that appear in natural language (`.`, `,`, `/`, `?`, `:`, `;`, `'`, `"`, `“`, `”`, `‘`, `’`, `...`, `…`, &c.) and programming-flavoured mathematical operators (`+`, `-`, `*`, `/`, `%`, `^`, `<`, `>`, `<=`, `>=`, `=`, `<>`, `->`, `→`, &c.).

The proper Unicode symbols should be available for any built-in language syntax or operator in the common vocabulary, always with an ASCII fallback. Some symbols should not be used at all:

 * <code>`</code>: A backtick is an accent mark, not a quote.
 * `$`: A dollar sign is a currency symbol, not a sigil.

Unabbreviated names (`fold_left`) should be preferred over abbreviations (`foldl`), but abbreviations (`max`) are preferable over symbols (`>?`) because even shortened words are more mnemonic and searchable than operators.
