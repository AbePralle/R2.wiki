# Syntax

    $id(token1,token2,...)

# Description

Meta-command that concatenates and converts one or more tokens into a single identifier token. Most often useful in conjunction with [macros](Defines-and-Macros#Macros).

# Examples

    local abcd = 394
    println $id($id(a,b),cd)  # 394