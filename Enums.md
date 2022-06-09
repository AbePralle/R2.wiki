# Syntax

    enum Name [attributes]
      ALPHA
      BETA
      GAMMA
    endEnum

    println Name.ALPHA         # ALPHA
    println Name.ALPHA.name    # ALPHA
    println Name.ALPHA.value   # 0
    println Name.ALPHA->Int32  # 0
    println Name.ALPHA->String # ALPHA
    println Name.categories    # [ALPHA,BETA,GAMMA]
    println Name.ALPHA == Name("ALPHA")  # true

    enum Name( x:Real64, y=-1:Int32 )
      CATEGORIES
        ALPHA(1.1) = 1
        BETA(2.2)
        GAMMA(3.3,3)

      METHODS
        method z->Int32
          which (this)
            case BETA: return 1
            others:    return 0
          endWhich
    endEnum

    println Name.ALPHA->Int32  # 1
    forEach (category in Name.categories)
      println "$ x:$ y:$ z:$"(category,category.x,category.y,category.z)
      # ALPHA x:1.1 y:-1 z:0
      # BETA x:2.2 y:-1 z:1
      # GAMMA x:3.3 y:3 z:0
    endForEach

    enum Flags [bitflags]
      ALPHA, BETA, GAMMA
    endEnum

    local flags = Flags.ALPHA | Flags.GAMMA
    trace flags.is_alpha  # true
    trace flags.is_beta   # false
    flags.is_alpha = false
    trace flags           # GAMMA

# Description
Enums are fast and efficient enumerated types. Underneath the hood they are implemented using pass-by-value compounds consisting of a single Int32 value. Any additional properties that are used to define enum categories are implemented as getter methods; they are not stored directly with each enum value.

# Attributes

Attribute    | Description
-------------|---------------
\[bitflags\] | Define category values as powers of two - `1, 2, 4, 8, ...` instead of `0, 1, 2, 3, ...`. A *bitflags* enum also defines bitwise operators `&`, `\|`, and `!` as well as access methods `is_x` for each category `X`.
