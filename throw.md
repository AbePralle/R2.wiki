# Syntax

    throw Exception( "Message" )
    throw Error( "Message" )
    throw ExceptionSubclass( ... )

# Description

Designates the current `Exception` (or `Exception` subclass) object as the *active exception*. Program execution halts, unwinds the call stack to the first `catch` of an active [`try/catch`](Try-Catch) that the active exception is `instanceOf`, and resumes execution starting with the statements inside the `catch`.

The built-in `Exception` subclasses are shown above. Throw and catch `Error` instead of `Exception` for the most part, on principle. All errors are exceptions but not all exceptions are errors.

