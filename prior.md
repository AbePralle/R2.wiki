# Syntax

    prior.method_name(args)

# Description

Calls the overridden version of a given method that the current class context overrides. Known as `super` in some languages.

# Example

    class Pet
      METHODS
        method init
          println "Initializing Pet"
    endClass

    class Cat : Pet
      METHODS
        method init
          prior.init
          println "Initializing Cat"
    endClass

    Cat()
    # Initializing Pet
    # Initializing Cat
