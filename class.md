# Syntax

    class XYZ
    class XYZ<<$Template,$Type,$Parameters>>
    class XYZ( property-arg:Type, ... )
    class XYZ : BaseClassOrAspect, BaseAspect, ...
    class XYZ [attributes]
    class XYZ<<$TemplateParams>>( property-args:Type, ... ) : BaseType, ... [attributes]
    class XYZ ...;
 
    class XYZ
      PROPERTIES
        name1 : Type
        name2 = initial_value
        name3 = initial_value : Type
        name4, name5, ... : Type
        nativeC "char* st;"

      NATIVE
        nativeCHeader "#include <stdio.h>"
        nativeCHeader @|#include <this>
                       |#include <that>
        nativeCCode ...
          @|void fn()
           |{
           |  ...

      METHODS
        ...
    endClass