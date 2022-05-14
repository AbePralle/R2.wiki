# Syntax

    class AnyClass
      METHODS
        method SOME_SIGNAL
          # default behavior of 'SOME_SIGNAL'

      STATES
        > ALPHA  # state ALPHA
          method ENTER
            # Commands executed when entering state ALPHA
          method LEAVE
            # Commands executed when leaving state ALPHA
          method SOME_SIGNAL
            # Version of SOME_SIGNAL executed when in state ALPHA
            [> BETA] # change state to BETA; equivalent to 'state = BETA'

        > BETA
          method ENTER
            ...
    endClass

    local obj = AnyClass()
    obj.SOME_SIGNAL
    ...

# Description
Here's a blog describing Rogue's State Machine Syntax: https://programbling.com/state-machine-syntax-in-rogue/