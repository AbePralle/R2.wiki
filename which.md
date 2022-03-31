# Inline Which

## Syntax

    which{ condition:result || condition:result || result }

## Description

The *inline which* is an expression that evaluates to one of two or more results based on various conditions. It is analogous to C's *decision operator* (AKA *ternary operator*), although the inline `which` can have any number of alternatives.

If the value is omitted from a `condition:value` pair, and only `condition` is given, the condition will be used as the value as well. So `which{ a || b }` is shorthand for `which{ a?:a || b }`. This rule does not apply to the final case in a `which{}`, which is always a value without a condition.

## Example

    forEach (rank in 1..10)
      println "$$ place" (rank,which{rank==1:"st" || rank==2:"nd" || rank==3:"rd" || "th"})
    endForEach

    # Output
    1st place
    2nd place
    3rd place
    4th place
    ...
