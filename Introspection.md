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

    @trace <<SomeType>>.global_properties # prints a PropertyInfo[] list
    @trace <<SomeType>>.global_properties//global_property_name.get_value
    <<SomeType>>.global_properties//global_property_name.set_value( new_value )

    @trace <<SomeType>>.properties # prints a PropertyInfo[] list
    @trace <<SomeType>>.properties//property_name.get_value( obj )
    <<SomeType>>.properties//property_name.set_value( obj, new_value )

# Description

- Only classes and methods that are used in the program or are marked `[essential]` are available through introspection at runtime - other classes and methods have been culled.
- `[essential]` methods can still be culled unless their context class is `[essential]` as well.
- Declaring a class with the `[api]` attribute implicitly makes all class methods `[essential]` - but not the class itself. Declare classes with the attributes `[essential api]` to make the class and all its methods `[essential]`.
- Declaring a module with the `[essential]` attribute implicitly makes all classes in the module `[essential]` as well.
- Declaring a module with the `[api]` attribute implicitly makes all classes in the module `[api]` classes.


