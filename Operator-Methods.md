# Syntax

## Operator Method Definitions

    class XYZ
      GLOBAL METHODS
        method operator+( left:XYZ, right:SomeType )->ResultType
          if (null) return ...
          return left.operator+( right )

        method operator+( left:SomeType, right:XYZ )->ResultType
          ...

        method operator?( operand:XYZ )->Logical
          if (operand is null) return false
          return operand.operator?

      METHODS
        method operator+( right:SomeType )->ResultType
          return ...

        method operator-( right:SomeType )->ResultType
          # Binary minus
          ...

        method operator-()->ResultType
          # Unary negate
          ...

        method operator?->Logical
          return ...

        method operator--()
          # Unary decrement
          ...

    endClass

## Definable Binary Operator Methods

See next section for comparison operator methods - `==`, `<`, etc.

Operator | Name
---------|-------------
\+        | Plus
\-        | Minus
\*        | Times
/        | Divide
%        | Mod
^        | Power
&        | Bitwise And
\|        | Bitwise Or
:<<:     | Bit Shift Left
:>>:     | Bit Shift Right
:>>>:    | Bit Shift Right with Sign Extend

## Definable Comparison Operator Methods

### Syntax

    GLOBAL METHODS
      method operator<>( left:ThisType, right:OtherType )->Int32
        return ... # negative if left < right, zero if left == right,
                   # positive if left > right

      method operator==( left:OtherType, right:ThisType )->Logical
        if (...) return true
        else     return false

    METHODS
      method operator<>( right:OtherType )->Int32
        ...

      method operator==( right:OtherType )->Logical
        ...

Rogue has seven value comparison operators: `==` `!=` `<` `<=` `>` `>=` `<>`.

All seven operators are supported by implementing a single method: `method operator<>(...)->Int32`. It should return a negative value if "this value"/left-hand value is less than the right-hand value, zero if equal, or positive if greater-than. The compiler generates code to interpret the results for a `<` operation, `>=`, etc.

If a class is not "comparable" in terms of greater-than and less-than, the `==` and `!=` operators can be implemented with `method operator==(...)->Logical`. Again the compiler takes care of adapting the result from `operator==()` for the `!=` operator.

It is never necessary for both methods to exist in a class, but if they do then `method operator<>()` will be used.

## Definable Unary Operator Methods

Operator | Name
---------|-------------
?        | Logicalize
\-       | Negate
++       | Increment*
--       | Decrement*
~        | Bitwise Xor
!        | Bitwise Complement (Bitwise Not)

* Note: both pre-increment and post-increment call the same `operator++` method on objects and compounds; same for pre/post-decrement. Either treat object & compound `++` as a standalone "increment" or else treat it as pre-increment-only.

# Description

When a binary operator is applied to two operands such as `a + b`, where `a` is type `A` and `b` is type `B`, the compiler chooses operator methods in the following order of preference:

1. `A.operator+(A,B)` (global method)
2. `A.operator+(B)`
3. `B.operator+(A,B)` (global method)

The advantage of global operator methods is that they can work with null references on the left-hand side.

The advantage of object (non-global) operator methods is that dynamic dispatch ensures that the operator method called depends on the type of the left-hand *object* rather than the type of the left-hand *reference*.

A developer might choose to use one or the other - or both in tandem as shown here:

    class XYZ
      GLOBAL METHODS
        method operator+( left:XYZ, right:SomeType )->ResultType
          if (null) return ...
          return left.operator+( right )

      METHODS
        method operator+( right:SomeType )->ResultType
          return ...

