# Operator Methods

For using operators on objects and compounds, see [[Operator Methods]].

# Arithmetic Operators

Operator | Description
---------|-------------------------
`+`      | Add
`-`      | Subtract (binary operator), Negate (unary operator)
`*`      | Multiply
`/`      | Divide (integer/integer division gives an integer result; division with one or two real numbers gives a real number result)
`%`      | Mod AKA Modulo AKA remainder (`18%10` &rarr; `8`, `-18%10` &rarr; `2`)
`^`      | Power (`2^8` &rarr; `256`)

# Assignment Operators

Operator | Description
---------|-------------------------
`=`      | Assign
`+=`     | Add-and-Assign (`a = a + b` &rarr; `a += b`)
`-=`     | Subtract-and-Assign
`*=`     | Multiply-and-Assign
`/=`     | Divide-and-Assign
`%=`     | Mod-and-Assign
`^=`     | Power-and-Assign
`&=`     | Bitwise-And-and-Assign
`\|=`    | Bitwise-Or-and-Assign
`~=`     | Bitwise-Xor-and-Assign
`:<<:=`  | Left-Bit-Shift-and-Assign (`a = a:<<:1` &rarr; `a :<<:= 1`)
`:>>:=`  | Right-Bit-Shift-with-Zero-Fill-and-Assign
`:>>>:=` | Right-Bit-Shift-with-Sign-Extend-and-Assign
`.=`     | Access-and-Assign (`st = st.leftmost(5)` &rarr; `st .= leftmost(5)`)

# Bitwise Operators

Operator | Description
---------|-------------------------
`&`      | Bitwise And
`\|`     | Bitwise Or
`~`      | Bitwise Xor (Bitwise Exclusive Or)
`!`      | Bitwise Complement (AKA Bitwise Not; unary operator; `!0` &rarr; `-1`)
`:<<:`   | Bit Shift Left
`:>>:`   | Bit Shift Right with Zero Fill
`:>>>:`  | Bit Shift Right with Sign Extend

# Comparison Operators

Operator | Description
---------|-------------------------
`==`     | Equals
`!=`     | Not Equals (Is Not Equal To)
`<`      | Less Than
`<=`     | Less Than or Equal To
`>`      | Greater Than
`>=`     | Greater Than or Equal To

# Conditional Context Access Operator

Operator | Description
---------|-------------------------
`?.`     | Conditional Context Access (`obj?.method` or `obj?.property?.method` etc.).

`alpha?.beta.?xyz(...)` is shorthand for the following:

    local temp1 = alpha
    if (temp1)
      local temp2 = temp1.beta
      if (temp2) temp2.xyz(...)
    endIf

# Context Access Operator

Operator | Description
---------|-------------------------
`.`      | Context Access (`obj.property`).

# Context Block Operator

Operator   | Description
-----------|-------------------------
`.[...]` | Context Block Operator that provides a better alternative to call chaining. See [[Context Blocks]].

# Conversion Operators

Operator | Description
---------|-------------------------
`->`     | Convert. Convert a value to a different type - `a->BType` converts value `a` to type `BType`. Convert automatically works with primitives. To work with objects and compounds, define `method to->Type` (e.g. `method to->String`) and those conversion methods will be automatically invoked when the operator is used.
<code>-&gt;(as&nbsp;Type)</code><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Cast-As. When called on reference `obj` of any type, `obj->(as SomeType)` produces a reference of type `SomeType` if `obj instanceOf SomeType`; otherwise it produces `null`.

# Expression Grouping Operator

Operator | Description
---------|-------------------------
`(...)`  | Parens (AKA Parenthesized Expression; `(5.0/9.0)*(f-32)`)

# Indexed Access Operator

Operator | Description
---------|-------------------------
`[...]`  | Indexed Access (AKA Element Access; `list[i] = x`). An *indexed get* `obj[i]` resolves to `obj.at(i)` (if available) or else `obj.get(i)`. An *indexed set* `obj[i] = x` resolves to `obj.set(i,x)`.

# Logical Operators

Operator | Description
---------|-------------------------
`and`    | Logical And
`or`     | Logical Or
`xor`    | Logical Exclusive Or
`not`    | Logical Not (unary operator - `not a`)
`?`      | Logicalize (unary operator - `a?`). Converts any type of value into a Logical. Non-zero primitives logicalize to `true`. For compounds, a logicalize [operator method](Operator-Methods) (`operator?`) is called if it exists, or else a Logical [conversion method](Conversion-Methods) must exist and that is called. Reference types are handled the same as compounds except that if neither an operator method nor a conversion method exists then any non-null reference becomes `true`.

# Reference Comparison Operators

Operator | Description
---------|-------------------------
`is`     | `a is b` returns true if `a` and `b` both reference the same object.
`is not` | `a is not b` returns true if `a` and `b` reference different objects.

# Stepper Operators

Operator | Description
---------|-------------------------
`++`     | Increment (`++a` is Pre-increment; `a++` is Post-increment)
`--`     | Decrement (`--a` is Pre-decrement; `a--` is Post-decrement)

# String-Indexed Access Operator

Operator | Description
---------|-------------------------
`//`     | `table//key` is shorthand for `table["key"]`. `table//key = value` is shorthand for `table["key"] = value`.

# Type Evaluation Operators

Operator     | Description
-------------|-------------------------
`instanceOf` | `a instanceOf T` returns true if object or type `a` is type `T` or is a direct or indirect subclass of type `T`.
`isType`     | `a isType T` returns true if object or type `a` is exactly type `T`. This is useful for evaluating template parameters and defined constants for code branching purposes.
`$isCompound`  | `$isCompound<<Type>>` evaluates to `true` if `Type` is a compound type. Note that enums count as compound types.
`$isEnum`      | `$isEnum<<Type>>` evaluates to `true` if `Type` is an enum type.
`$isPrimitive` | `$isPrimitive<<Type>>` evaluates to `true` if `Type` is a primitive type.
`$isReference` | `$isReference<<Type>>` evaluates to `true` if `Type` is a reference type (object or aspect).

# Operator Precedence

- The operators below are listed from lowest to highest precedence.
- Assignment operators (`=`, `+=`, ...) are statement-level operators, not expression-level operators. They do not result in a value, cannot be nested in a larger expression, and are not listed here.
- Conditional Context Access (`?.`) is a statement-level operator.

Operator | Description
---------|-------------------------
`xor`    | Logical Exclusive Or
`or`     | Logical Or
`and`    | Logical And
`==` `!=` `<` `<=` `>` `>=` | Comparison
`is` `is not` `instanceOf` `isType` | Reference Comparison and Type Evaluation
`~`      | Bitwise Xor (Bitwise Exclusive Or)
`\|`     | Bitwise Or
`&`      | Bitwise And
`+` `-`  | Add and Subtract
`:<<:` `:>>:` `:>>>:` | Bit Shifts (note that Rogue bit shifts have higher precedence than Add & Subtract, unlike C-family languages)
`*` `/` `%` | Multiply, Divide, and Mod
`^`         | Power
`!` `not` `-` `++` `--` | Bitwise Complement, Logical Not, Negate, Pre-increment, Pre-decrement (unary prefix operators)
`++` `--` `?`  | Post-increment, Post-decrement, Logicalize (unary postfix operators)
`.` `.[...]` `[...]` `//` `->` `->(as Type)` | Access, Context Block, Indexed Access, String-Indexed Access, Convert, Cast-As
`(...)`      | Expression Grouping
