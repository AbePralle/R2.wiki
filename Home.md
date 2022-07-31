# Index

Link | Description
-----|-------------
`+` `-` `*` `/` `%` `^`                   | [Arithmetic Operators](Operators#Arithmetic-Operators)
`==` `+=` `-=` `*=` `/=` `%=` `^=`<br>`&=` `\|=` `~=`<br>`:<<:=` `:>>:=` `:>>>:=`<br>`.=` | [Assignment Operators](Operators#Assignment-Operators)
`&` `\|` `~` `!`<br>`:<<:` `:>>:` `:>>>:` | [Bitwise Operators](Operators#Bitwise-Operators)
`==` `!=` `<` `<=` `>` `>=`               | [Comparison Operators](Operators#Comparison-Operators)
`.`                                       | [Context Access Operator](Operators#Context-Access-Operator)
`?.`                                      | [Conditional Context Access Operator](Operators#Conditional-Context-Access-Operator)
`.[...]`                                | [Context Block Operator](Operators#Context-Block-Operator)
`->` `->(as Type)`                        | [Conversion Operators](Operators#Conversion-Operators)
`(...)`                                   | [Expression Grouping Operator](Operators#Expression-Grouping-Operator)
`(value1,value2...)` `(name1:value1,...)` | [Tuple Creation](Tuples)
`[...]`                                   | [Indexed Access Operator](Operators#Indexed-Access-Operator)
`//`                                      | [String-Indexed Access Operator](Operators#String-Indexed-Access-Operator)
`and` `or` `xor` `not` `?`                | [Logical Operators](Operators#Logical-Operators)
`is` `is not`                             | [Reference Comparison Operators](Operators#Reference-Comparison-Operators)
`++` `--`                                 | [Stepper Operators](Operators#Stepper-Operators)
`instanceOf` `isType` `isCompound` `isPrimitive` `isReference` | [Type Evaluation Operators](Operators#Type-Evaluation-Operators)
[`=>`](functions) | `obj => m` creates a callback function that calls `obj.m(...)` when invoked.
`@[...]` | Creates a Value list using the same internal syntax as a JSON array.
`@{...}` | Creates a Value table using the same internal syntax as a JSON object. With `key:value` pairs, the key can be either a literal string or an identifier (`local person = @{ name:{first:"Abe",last:"Pralle"}, id:1 }`).
`@property_name`                          | Performs a [direct property access](Classes#Direct-Property-Access) that bypasses [getter](Classes#Property-Getters) and [setter](Classes#Property-Setters) methods.
`%value`  | Calls [`description()`](description()-and-to--String) on the value if non-null or else evaluates to literal String `"null"`.
[`<<TypeName>>`](Introspection#Literal-TypeInfo) | Returns the `TypeInfo` metaclass of the specified type name. Part of Rogue's [[Introspection]] (AKA Reflection) system.
\[abstract\]    | `[abstract]` classes cannot be instantiated, but they can be extended and they can be used as object reference types. `[abstract]` methods have a signature (specification) but no statements (definition). They must be overridden in an extended class or else the extended class must also be `[abstract]`. Classes containing `[abstract]` methods must in turn be declared `[abstract]`.
\[append\]    | [[Aspects]] and [[Augments]] can mark methods as `[append]`, which merges them with any existing method in the target class.
[\[api\]](Classes#Attributes) | A [module](Modules) marked `[api]` ensures unused classes and all of their methods are part of the transpiled C output. When used on a class, ensures the class and all methods are part of the transpiled C output. When used on a method, ensures the method is - again - part of the transpiled C output.
[aspect](Aspects) | Aspects are similar to Java *interfaces* but also allow for property and method definitions.
[augment](Augments) | Augments can modify classes outside of their original definitions. This can be used for separation of concerns or to patch a class definition.
[\[bitflags\]](Enums) | An enum with the `[bitflags]` attribute defines its category values as powers of two - `1,2,4,8,...` instead of `0,1,2,3,...`.
[[block]] | An independently-scoped block of code.
[Byte](Primitives#Byte)           | Unsigned 8-bit integer (unsigned char).
[CATEGORIES](Enums)               | The default class section for an `enum`.
[Character](Primitives#Character) | Unsigned 32-bit value designed to hold Unicode characters.
[class](Classes)                  | Define a new datatype as a standard *object class* or a pass-by-value *compound class*.
[[Comments]]   | `# single-line`, `#{...multi-line...}#`, `----...HR comment...`, `====...HR comment...`.
[[Compounds]]  | Compounds are pass-by-value objects.
[[contingent]] | `contingent` control structure (`contingent`/`necessary`/`sufficient`/`escapeContingent`/`satisfied`/`unsatisfied`/`endContingent`).
[[Conversion Methods]] | Methods that define how conversions between various types are performed.
[$defaultValue\<\<OfType\>\>]($defaultValue) | A templated command that evaluates to the default value of a given type (0/false/null/etc.).
[$define](Defines-and-Macros#Defines) | Define an identifier as an arbitrary expression.
[ensure\<\<variable\>\>(args)](ensure) | A templated command that creates and assigns a new object if the given reference variable is null or zero.
[enum](Enums)  | Create an enumerated type.
[escapeBlock escapeContingent escapeForEach escapeIf escapeLoop escapeTry escapeWhile](Escape-Commands) | Escape commands analogous to `break` in C-family languages.
[\[essential\]](Classes#Attributes) | A [module](Modules) marked `[api]` ensures unused classes and all of their methods are part of the transpiled C output. When used on a class, ensures the class and all methods are part of the transpiled C output. When used on a method, ensures the method is - again - part of the transpiled C output. When used on a `[singleton]`, also ensures the singleton is created on launch instead of waiting until the first access.
[$exists&lt;&lt;...&gt;&gt;]($exists) | Templated meta-command the evaluates to `true` or `false` depending on whether the enclosed *access commmand* is valid. Valid access commands are `TypeName`, `Constructor(...)`, and `object.access(...)`.
[\[export\]](Modules#uses) | A `uses` attribute which specifies that a module used by this module is also automatically used by any other modules that use this module.
[\[faux\]](PROPERTIES#Attributes) | A property attribute used to create a Rogue-side reflection of a native property.
[$fileBytes(...)]($fileBytes-and-$fileString) | Meta-command that loads a file as a Byte[] list at compile time.
[$fileString(...)]($fileBytes-and-$fileString) | Meta-command that loads a file as a literal String at compile time.
[[forEach]]    | A control structure to iterate over all the values in a collection or a numerical range.
[Function](Functions) | Defines a function type.
[function](Functions) | Defines a function.
[Functors](Methods) | Convenience syntax that allows objects to be used like functions. If a class defines a `method call(...)`, then writing `obj(...)` translates into `obj.call(...)`. 
[GLOBAL METHODS](Methods#GLOBAL-METHODS) | Begins a [class](Classes#Global-Methods) section that defines global methods (AKA static methods).
[GLOBAL PROPERTIES](Classes#GLOBAL-PROPERTIES) | Begins a class section that defines global properties (AKA static properties).
[$id(...)]($id) | Meta-command that concatenates and converts one or more tokens into an "identifier" token.
[if/elseIf/else/endIf](if) | Standard conditional control structure.
[if-local](if#If-Local)    | Similar to Swift's `if-let`.
[[$include]]   | Includes the specified file as part of the project.
[instanceOf](Operators#Type-Evaluation-Operators) | Type evaluation operator.
\[insert\]    | [[Aspects]] and [[Augments]] can mark methods as `[insert]`, which merges them with any existing method in the target class.
[$isCompound\<\<Type\>\>](Operators#Type-Evaluation-Operators) | Type evaluation operator.
[$isDefined(...)]($isDefined) | Evaluates to `true` if the specified ID has been `$define`d, or `false` if not.
[$isEnum\<\<Type\>\>](Operators#Type-Evaluation-Operators) | Type evaluation operator.
[$isPrimitive\<\<Type\>\>](Operators#Type-Evaluation-Operators) | Type evaluation operator.
[$isReference\<\<Type\>\>](Operators#Type-Evaluation-Operators) | Type evaluation operator.
[isType](Operators#Type-Evaluation-Operators) | Type evaluation operator.
[Int32](Primitives#Int32) | 32-bit integer (int).
[Int64](Primitives#Int64) | 64-bit integer (long long int).
[[Lists]] | Rogue uses mutable arrays called Lists (AKA array-lists).
[[local]] | Declares local variables.
[$localDefine](Defines-and-Macros#Defines) | A define that is scope-limited to the remainder of the current file.
[$localMacro](Defines-and-Macros#Macros) | A macro that is scope-limited to the remainder of the current file.
localize | `localize x` is shorthand for `local x = x`. It's a more elegant way to cache a local copy of a property or method call.
[Logical](Primitives#Logical) | `true` or `false` (boolean).
[loop/loop(n)/endLoop](loop)  | Simple loop structure for infinite loops and fixed count loops.
[$lowercase(...)]($lowercase) | Meta-command that concatenates and converts one or more tokens into a literal lowercase string token.
[$macro](Defines-and-Macros#Macros) | Create a function-style macro that replaces its call with a parameterized code block.
[METHODS](Methods#METHODS) | Begins a [class](Classes#Methods) section containing object methods.
[module](Modules#module)      | Sets the module (namespace) that any following program elements will belong to.
[mutating](Methods#Attributes) | Allows a compound method to alter properties of `this` compound.
[NATIVE](Native-Code#NATIVE)  | Begins a native code [class](Classes#NATIVE) section.
[native](Native-Code#Native-Properties)| Specifies a native property belonging to a class.
[nativeHeader](Native-Code#nativeHeader) | Arbitrary code written to the generated `.h` file.
[nativeCode](Native-Code#nativeCode)     | Arbitrary code written to the generated `.c` file.
[necessary](contingent) | Conditional control change for the enclosing `contingent`.
[new\<\<expression\>\>(args)](new) | Templated operator that uses the type of the template expression to create a new object.
[[nextIteration]] | Proceeds to the next iteration of the current loop, skipping any remaining statements in the current iteration. Analogous to `continue` in C-family languages.
[null](Objects-and-References#Literal-Null) | A null object reference.
[[Operator Methods]] | Methods that allow math operators (`+`, `-`, etc.) to be used with objects and compounds.
[[Optional Types]] | Any type name ending with `?` is an optional type.
[\[preferred\]](Methods#Attributes) | A `[preferred]` method will be chosen among otherwise ambiguous methods when resolving a call.
[[Primitives]] | Built-in pass-by-value variable types: Logical, Byte, Character, Int32, Int64, Real32, Real64.
[[print]]      | Print one or more expressions to the standard output.
[[println]]    | Print zero or more expressions to the standard output followed by a newline.
[[prior]]      | Calls the overridden version of a method. Known as `super` in some languages.
[\[propagated\]](Methods#Attributes) | A `[propagated]` method is treated as an override in extended classes instead of being inherited, which affects the types of `this` and `ThisType`.
[[PROPERTIES]] | A [class](Classes#Properties) section that declares object properties (instance variables/member variables).
[Real32](Primitives#Real32) | 32-bit real number (float).
[Real64](Primitives#Real64) | 64-bit real number (double).
[$requireRogue](Directives-and-Meta-Commands#$requireRogue) | Specifies the minimum version of Rogue required to compile.
[return](Routines)  | Terminates execution of the current method or routine, optionally returning a value.
[$rogueVersion](Directives-and-Meta-Commands#$rogueVersion) | Evaluates to a string containing the version of Rogue supported by the compiler.
[roguec](RogueC)    | The Rogue compiler.
[routine](Routines) | A global-scope/module-scope procedure (AKA function).
[satisfied](contingent) | A `contingent` clause executed when a contingent has a `sufficient` condition or if all contingent statements execute with all `necessary` conditions evaluating to `true`.
[singleton](Classes#Singletons) | Allows the type name to be used as a reference to a singleton object of that type.
[$sourceFilepath](Directives-and-Meta-Commands#$sourceFilepath) | Evaluates to the String filepath of the current source file.
[$sourceLine](Directives-and-Meta-Commands#$sourceLine) | Evaluates to the Int32 current line number.
[STATES](State-Machine-Syntax) | Begins a class section of state machine syntax.
[$string(...)]($string) | Meta-command that concatenates and converts one or more tokens into a literal string token.
[[String]]     | Built-in variable type for storing text.
[subclass](Anonymous-Subclasses) | Begins an anonymous subclass definition.
[sufficient](contingent) | Conditional control change for the enclosing `contingent`.
[[swapValues]] | `swapValues(a,b)` exchanges the values of variables `a` and `b`.
[[Tables]] | Rogue uses Tables to implement key-value collections (AKA dictionaries or maps).
[$target(...)]($target)  | Compile-time check to determine if a particular compile target has been specified.
[[temporarily]]          | Temporarily reassigns an existing value within the scope of this control structure.
ThisType | A special type name that resolves to the current type context.
[[throw]]      | Throws an exception that can be handled with a `try/catch` further up the call stack.
[[trace]]      | Print debug info.
[try/catch](Try-Catch) | Exception handling.
[[Tuples]] | Ad-hoc compounds that can group multiple values without explicitly defining a class.
[typeOf\<\<expression\>\>(args)](typeOf) | A templated command that invokes a type access based on the type of an arbitrary expression. 
undefined  | A literal of type `Value`, equivalent to `Value()`.
[unsatisfied](contingent) | A `contingent` clause executed when a `necessary` `contingent` condition is false.
[$uppercase(...)]($uppercase) | Meta-command that concatenates and converts one or more tokens into a literal uppercase string token.
[[use]]        | Allows structured access to arbitrary resources.
[uses](Modules#uses) | Includes the specified module file and adds its namespace to the current module.
[which{a:x\|\|y}](which#Inline-Which) | The *inline which* is analogous to C's *decision operator* (AKA ternary operator).
[which/case/others/endWhich](which) | Selection control structure analogous to `switch`.
[whichIs/case/others/endWhichIs](which#whichIs) | Similar to `which` but uses `is` instead of `==` to test.
[while/endWhile](while) | Standard conditional loop.
