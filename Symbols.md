Symbols are a fundamental part of any programming system.

## Cult Symbols

This is a work in progress.

`symbol-value@name-space:name-layer`

This means `symbol-value:` is a keyword, a symbol referencing itself in the anonymous name-layer. This means `symbol-value` references the current scope first (or other default namespace resolution system, rather than an absolute-namespace). Symbols can include a diverse array of other characters. Parsing symbol values beyond these three parts is not recommended, however this can be done in an organizational way, with special lookup functions to do the parsing. Some examples:

* Using `/` as a pathing mechanism (with a trailing / typically being invalid - or at least, not going to work well - a lone `/` or one with just symbols, typically represents devide or some special operator) one can represent symbols that are inside of other symbols. This could represent scopes, or namespacing in types.
  * Functions: `some-method/specific-implementation`
  * Types: `SomeType/some-value` (looking this up at run-time would require introspection)
* Using `#` as an anchor mechanism one can represent variants of a symbol.
  * Versions: `#5.0.8`
  * Dates: `#20181002`

Name-spaces are typically `.` delimited (e.g. like java namespaces, but not backwards), and one should avoid indexing into them too often (better instead to import the name-space into the current scope or name-space; perhaps with renames). These are a way to describe an absolute context for a symbol.

Name-layers effect change in how the system interprets the request. For example an anonymous symbol represents a self referential symbol in most cases. In an interpreter `foo:exec` might represent an executable object (vs `foo:value` which might represent the object that generated it or `foo:doc` which might represent the documentation or `foo:ast` for the abstract syntax tree; these all represent the same object... more or less).