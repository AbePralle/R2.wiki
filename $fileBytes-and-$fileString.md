# Syntax

    local bytes = $fileBytes("filename.bin")  # type Byte[]
    local text = $fileString("filename.txt")  # type String[]

# Description
`$fileBytes` and `$fileText` load the specified file at compile time and makes the content available as a literal Byte[] list or a literal String. These two commands are ways to embed data files in program source code.

For example, suppose a project's `Source/` folder contains a file `"ABC.txt"` and the content of the file is `ABC`. The following two lines would be equivalent:

    local text = "ABC"

or

    local text = $fileString("ABC.txt")

