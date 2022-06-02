# Syntax

    # Table type with String-to-Int32 mappings
    local table : [String:Int32]

    # Create a new [String:Int32] table
    local table = [String:Int32]

    # Implicitly-typed literal table with String:Int32 key:value pairs
    local table = { "one":1, "two":2 }

    # Any identifiers used as keys automatically become strings
    local table = { one:1, two:2 }

    # Explicitly-typed literal table
    local table = [String:Int32]{ one:1, two:2 }
