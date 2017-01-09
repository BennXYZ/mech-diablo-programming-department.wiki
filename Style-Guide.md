**Namen**

1. We use Allman style braces, where each brace begins on a new line. A single line statement block can go without braces but the block must be properly indented on its own line and it must not be nested in other statement blocks that use braces.
2. We use camelCase for protected and private fields and use readonly where possible. Also use camelCase for parameters.
3. We use PascalCasing to name all our public constant variables, propteries, functions (including constructor), classes, interfaces and structs.
4. We avoid "this." unless absolutely necessary.
5. We always specify the visibility, even if it's the default (i.e. private string foo not string foo). Visibility should be the first modifier (i.e. public abstract not abstract public).
6. Namespace imports should be specified at the top of the file, outside of namespace declarations.
7. Remove all unused namespace imports
8. Avoid more than one empty line at any time.
9. We use PascalCasing for all enum types (i.e. Color.Red, Enum.Type)
10. Add on top of each .cs file a file description
``` C#
/* 
 * Purpose: short description
 * Author: your name
 * Date: dd.mm.yyyy
 */
```