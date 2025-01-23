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

GENERAL QUESTIONS:
- witch class use only static methods? witch are objects?
- what is the difference between Analayzer, Validator and Sjavac?
- ScopeManeger methods
- note the use of Enum for scope kind and vars type



| Number | Description              | Responsible | Progress | Notes       |
|--------|--------------------------|-------------|----------|-------------|
| 5.1    | File reader              | Rotem       | Done     | Static methods only. read the file, delete comments line and spaces, return list of lines   |
| general| SJavac (former Analizer) | Rotem       | Done     | run on the file and for each part send to the relevent parser            |
| general| SymbolTable              | Rotem       | Done     | manage scopes, initiliaed in Analyzer (keep a list for any kind of vars and methods in the whole code) - vector os scopes, for every scop, a dictionary (key - name, value - type); public methods: addScope, removeScope, addVarToScope, isVariableDeclared, getVarType. Throws SynbolTable exception if the var already exists in the scope or if there is a problem in the scopes
| general| SkopeManager             | Rotem       | Done     | responsible  for managing scopes validity. Being called from the Parsers or the Validator
| genearl| Validator                | Maayan      |          | Static methods only? checks specific constraints, send to the relevant parser
| 5.2-5.4| Parser interfacr         | Maayan      | Done     | Static methods only? all the other parser implemets it
| 5.2    | Declaration parser (class)  | Maayan      |  Done        | declaration, referring - Implement Parser Interface       |
| 5.2    | Assignment parser (class)  | Maayan      |  Done     | assigning values, referring - Implement Parser Interface       |
| 5.3    | Methods parser (class)   | Rotem       | in progress     | declaration, checking legal code in it, calling fron other methods - Implement Parser Interface         |
| 5.4    | if & while parser (class)| Rotem       | Done     | Implement Parser Interface            |
| general| re-think the main SJavac after implement all Parser    | Rotem & Maayan    |          |             |
| 6      | Exceptions               | Rotem & Maayan |          | in any class            |
|   ?    | Scopes                    | Rotem & Maayan |          | We need to know somehow in which method are we. The assignment can be only inside the method         | 





