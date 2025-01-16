Welcome to the OOP-ex5 wiki!

recomended packages to use:
- java.utils
- java.text
- java.io
- java.lang
- java.util.function

required:
- java.util.regexp.Matcher
- java.util.regexp.Pattern

For every part, begin by reading 5.1 and 5.5 for general comments




| Number | Description           | Responsible | Progress | Notes       |
|--------|-----------------------|-------------|----------|-------------|
| general| Tokenizer             | Rotem          |          | delete coments and spaces, get the next valid token in a line |
| 5.1    | Comments and spaces   | Rotem          |          | should be in the tokeniser?     |
| 5.2    | Varibles parser      |  Rotem           |          | declaration, assigning values, referring - Implement Parser Interface       |
| 5.3    | Methods parser        | Rotem           |          | declaration, checking legal code in it, calling fron other methods - Implement Parser Interface         |
| 5.4    | if & while parser     | Rotem            |          | Implement Parser Interface            |
| general| Analizer              | Rotem            |          | run on the file and for each part send to the relevent parser            |
| general| SymbolTable           | Rotem             |          | manage scopes, used in VariablesParser and MethodsParser (kep a list for any kink of vars and methods)
| genearl| Validator             |Rotem            |          | checks specific constraints, such as type
| general| File reader           | Rotem            |          | responsible for reading the file
| general| SkopeManager          |                |          | responsible  for managing scopes validity
| 6      | Exceptions            | Maayan & Rotem |          | in any class            |




