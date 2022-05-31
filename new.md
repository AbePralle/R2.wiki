# Syntax

    local a = SomeType(x)
    local b = new<<a>>(y)  # equivalent to: local b = SomeType(y)

# Description

`new` is a templated operator that uses the type of the template expression to create a new object. This is useful when the desired type is complex, obscure, or just long and it is easier to reference a variable or expression of that type.

The template expression is not included in the compiler output so no expressions with desired side effects should be used.

# See Also
- [[ensure]]