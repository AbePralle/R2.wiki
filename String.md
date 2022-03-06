# Description
Rogue strings are always stored as UTF-8.

# Literal Strings

    "double-quote literal string"
    'single-quote literal string'
    ''two-quote literal string''
    @|verbatim
     |string
     |...

# Notes
- A `'single-quote literal string'` must have more than one character or else it will be treated as a [Character](Primitives#Character) instead of a `String`.
- **Verbatim Strings** include everything exactly as typed. Escape characters have no effect.

# Escape Characters
To-do.
