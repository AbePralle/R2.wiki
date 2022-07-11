# `$include`

## Syntax

    $include "Path/Filename.rogue"
    $include Path/Filename.rogue
    $include "Filename"
    $include Filename

## Description
- Quotes can be omitted if the filepath uses standard alphanumeric characters and `~/:\`.
- The `.rogue` filename extension can be omitted.

# `$autoinclude`

## Syntax

    $autoinclude "Path/ClassName.rogue"
    $autoinclude Path/ClassName.rogue
    $autoinclude "ClassName"
    $autoinclude ClassName

## Description
- Registers the given file with the compiler but waits to `$include` it until type `ClassName` is referenced in the code.
- For example, the Standard Library contains the line `$autoinclude Standard/Set`. This means that `Standard/Set.rogue` will only be included if type `Set` is referenced elsewhere in the project.
- Due to the compiler's internal order of operations, autoincludes should not augment external classes - the result is undefined.
