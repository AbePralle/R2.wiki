# Syntax

    # Local variable that can reference a list of Int32 values.
    local list : Int32[]   

    # Local variable referencing an empty Int32[] list.
    local list = Int32[]

    # An implicitly-typed list of Int32 values 1 through 5.
    local list = [1,2,3,4,5]

    # An explicitly-typed list of Int32 values 1 through 5.
    local list = Int32[][1,2,3,4,5]

    # A list of Int32 lists.
    local list = Int32[][][ [1,2], [3,4,5], [6] ]
