# Syntax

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

# Description

Any given `if` statement must consist of all single-line or all multi-line alternatives. They cannot be mixed & matched.