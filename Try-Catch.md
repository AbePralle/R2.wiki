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
