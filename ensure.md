# Syntax

    local a : SomeType
    ensure<<a>>(x)  # equivalent to: if (not a) a = SomeType(x)

# Description

`ensure` is a templated command that distills a common boilerplate pattern into a succinct statement.

# See Also
- [[new]]