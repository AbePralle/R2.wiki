# Syntax

    try
      # code
    catch ( err:MoreSpecificExceptionSubclass )
      # code
    catch ( ExceptionSubclassWithoutVariable )
      # code
      ...
    catch ( err:MoreGeneralExceptionSubclass )
      # code
    endTry

# `escapeTry`
`escapeTry` lets you escape (AKA break out of) a `try` block. This command can also be used in a `catch` block that is part of a `try`.