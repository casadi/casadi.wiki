## Changes from version 1.3.0beta to trunk 

  * A major rewriting effort of the Modelica XML parsing has taken place. The changes are not backward compatible.
  * The function "symbolic" has been removed and replaced by "ssym". Symbolic variables can now be created by either SX("name")/MX("name") (scalar-style) or ssym("name",d1,d2)/msym("name",d1,d2) (matrix-style).
  * The characters ()[]{},; and whitespace are no longer valid variable names
