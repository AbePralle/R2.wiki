# Definition Syntax

    routine name
    routine name->ReturnType
    routine name( alpha:Alpha, beta=default_value:Beta, ... )
    routine name( ... )->ReturnType
      ...
      return result
    endRoutine

# Call Syntax

    name
    name()
    name( arg1, arg2, ... )
    local result = name(...)

# Description

A `routine` is a module-global procedure (AKA function).
