# Standard If

## Syntax

    if (condition) single; line; statements

    if (condition)     single-line-statements
    elseIf (condition) single-line-statements
    elseIf ...
    else               single-line-statements

    if (condition)
      multi-line-statements
    endIf

    if (condition)
      multi-line-statements
    elseIf (condition)
      multi-line-statements
    elseIf ...
      ...
    else
      multi-line-statements
    endIf

## Description

Any given `if` statement must consist of all single-line or all multi-line alternatives. They cannot be mixed & matched.

# If-Local

## Syntax
    if local x = standard_or_optional_expression
      # This 'if' body executes if x is standard and non-zero/non-null or is optional and exists.
    elseIf local x = another_standard_or_optional_expression
      ...
    else
      ...
    endIf

## Description
- Similar to `if-let` in Swift.
