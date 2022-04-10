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

        method operator--()->ResultType
          # Unary decrement
          ...

    endClass

## Definable Binary Operator Methods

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

## Definable Unary Operator Methods

Operator | Name
---------|-------------
?        | Logicalize
\-        | Negate
++       | Increment*
--       | Decrement*
~        | Bitwise Xor
!        | Bitwise Complement (Bitwise Not)

* Note: there are not separate methods for Pre-Increment vs. Post-Increment (and same with Decrement). Instead the RogueC compiler will ensure that an increment or decrement method is called at the appropriate time.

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

