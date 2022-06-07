# Syntax

    class Name( first:String, last:String )
      METHODS
        method description()->String
          return "Name($,$)"(first,last)

        method to->String
          return "$ $"(first,last)
    endClass

    local name = Name( "Abe", "Pralle" )
    println name          # Abe Pralle
    println name->String  # Abe Pralle (crashes if 'name' is null)
    println "" + name     # Abe Pralle (or "null" if 'name' is null)
    println %name         # Name(Abe,Pralle) (or "null")

# Description

Rogue's object API utilizes two methods for converting objects to text for printing purposes and other purposes: `description()` and `to->String`.

Classes should implement these methods according to the following principles:

Method        | Description
--------------|----------------------
description() | Provides information *about* an object, compound, or primitive without necessarily converting it to a string. For example, a `Character[]` list `description()` might return `[H,e,l,l,o, ,W,o,r,l,d]`.
to->String()  | [Conversion method](Conversion-Methods) that converts the object, compound, or primitive to a `String` representation. That same `Character[]` list's `to->String` might return `Hello World`. `print`ing a reference type implicitly calls `to->String` on that reference, if non-null.

In practice most classes won't define both methods. Default implementations of `description()` call `to->String` so if just one method is defined, it should be `to->String`.

# Operators

Operator       | Description
---------------|--------------------
%obj           | Invokes `obj.description()` if `obj` is non-null; otherwise evaluates to literal String `"null"`. Can be used on any data type: reference, primitive, or compound.
obj->String    | Calls `to->String` on `obj`. `obj` must be non-null.
"" + String    | Utilizes the built-in String concatenation mechnaism to call `to->String` on `obj` if `obj` is non-null or else evaluates to literal String `"null"`.