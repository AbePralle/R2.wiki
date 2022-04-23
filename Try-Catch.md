# Syntax

    try
      # code
    catch ( err:MoreSpecificExceptionSubclass )
      # code
    catch ( ExceptionSubclassOnly )
      # code
      ...
    catch ( err:MoreGeneralExceptionSubclass )
      # code
    endTry
