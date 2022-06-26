# Syntax

    local type_info = <<TypeInfo>>
    # OR
    local type_info = TypeInfo.type_info

    @trace type_info.global_methods
    @trace type_info.methods

    local global_m = type_info.find_global_method( "name" )  # name only
    # OR
    local global_m = type_info.find_global_method( "name(Rogue::Int32)" )  # exact signature
    # OR
    local global_m = type_info.find_global_method( "name", 1 )  # name and arg count
    global_m( 5 )          # Invoke with a single arg
    global_m( @[5,"st"] )  # Invoke with multiple args

    local m = type_info.find_method( ... )
    m( object )             # call on object without any args
    m( object, 5 )          # call with one arg
    m( object, @[5,"st"] )  # call with multiple args

    local result = m(object,args)->Int32  # Cast 'Value' result to specific type if desired

