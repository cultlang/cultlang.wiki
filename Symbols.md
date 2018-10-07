Symbols are a fundamental part of any programming system.

## Cult Symbols

This is a work in progress.

`symbol-value@name-space:name-layer`

This means `symbol-value:` is a keyword, a symbol referencing itself in the anonymous name-layer. This means `symbol-value` references the current scope first (rather than an absolute-namespace). Symbol-values typically use / as a pathing mechanism, with a trailing / typically being invalid (or at least, not going to work well); symbols can include a diverse array of other characters, but caution should be used, consider placing other information somewhere else in your system.

Namespaces are typically `.` delimited (e.g. like java namespaces, but not backwards), and one should avoid indexing into them too often (better instead to import the name-space into the current scope or name-space; perhaps with renames).