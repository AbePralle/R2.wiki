# Defines

## Syntax

    $define IDENTIFIER expression

## Description
Similar to C's `#define`.

When one file includes another, all defines in the directly or indirectly-included files are available for use before the original file continues being parsed.

Defines are applied recursively.

## Examples

    $define HELLO "Hello World!"
    $define HW println HELLO
    HW  # Prints: "Hello World!"

# Macros

