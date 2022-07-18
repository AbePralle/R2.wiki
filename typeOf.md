# Syntax
    typeOf<<expression>>
    typeOf<<expression>>(args)

# Examples
    local a = Number(5)
    local b = typeOf<<a>>(6)
    trace a, b  # a:5, b:6

# Description
A templated command that invokes a type access based on the type of an arbitrary expression.