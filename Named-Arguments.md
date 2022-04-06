# Flag Parameters and Default Parameters

    method m( ..., &flag, &base=10 )

Declaring a parameter with `&name` is shorthand for `name=false:Logical`. This is called a **flag parameter**.

Declaring `&name=10` is shorthand for `name=10:Int32`. Declaring `&name:Int32` is shorthand for `name=0:Int32`. These are called **default parameters**. Flag parameters are a specialized kind of default parameter.

Default parameter syntax is independent of but complementary to the **named arguments** call syntax, below.

# Named Arguments

## Call Syntax

    obj.m( ..., &flag )
    obj.m( ..., &!flag )
    obj.m( ..., &base=16, &flag )
    local flag = ...
    obj.m( ..., &=flag )

## Description

*Any* argument can be passed as a named argument by writing `&parameter_name` in one of several possible variations:

Named Argument | Description
---------------|------------------------
&name          | Passes `true` to parameter `name`.
&!name         | Passes `false` to parameter `name`.
&name=value    | Passes `value` to parameter `name`.
&=name         | Passes `name` to the parameter of the same name. Equivalent to `&name=name`.

Reasons to use named arguments include:

1. Named arguments can be in any order. If there are several flags or options for a command, developers don't need to remember which order to write them in.
2. Named arguments (and corresponding flag parameters) reduce boilerplate syntax, with `flag=false:Logical` becoming simply `&flag`.
3. Named arguments make code easier to follow.

If there is a mix of named and non-named (positional) arguments, the named arguments are assigned to parameter slots first and then the positional arguments are added into the gaps. For example, if method `m(a:Int32,b:Int32,c:Int32,d:Int32)` is called with `m(&c=3,1,2,4)`, that's equivalent to calling `m(1,2,3,4)` using only positional parameters.