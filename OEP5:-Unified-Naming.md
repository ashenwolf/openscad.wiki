# OEP5: Unified Naming
Problems:
* OpenSCAD has multiple disjoint namespaces for variables, functions and modules.
  As a result, it is currently impossible to pass a function as an argument to another function,
  which is a feature useful for generalized extrusion.
* OpenSCAD has confusing scoping rules for variables.
  Even though OpenSCAD is conceptually a functional (single assignment) language,
  it is not an error to define the same variable twice, with different values, in the same scope.
  When you do so, it sometimes works, but the behaviour is extremely confusing and undocumented.
  Users are led to believe that variables are reassignable, and that OpenSCAD must
  be like an imperative programming language with reassignable variables, which it is not.
  In fact, this behaviour is a side effect of a facility for overriding definitions within
  a script. Definitions in the main script can be overriden from the command line,
  and definitions in an included script can be overridden from the parent script that contains
  the `include` statement.
  But that's not clearly documented either.
* OpenSCAD does a poor job of reporting error messages for bad code.
  * A reference to an undefined variable (eg due to a typo) is not reported.
  * No error is reported if you pass too few or too many arguments
    to a function or module.

We propose to enhance OpenSCAD to solve these problems.
The primary ideas are:
* Use a single namespace for all named entities.
* Use a single consistent syntax for defining all named entities.
  The syntax is: "name = entity". Since this syntax is now used as well for function and module
  definitions, users will be less likely to confuse this syntax with an assignment statement.
* Use simple, consistent scoping rules, which work the same for all entity types.
  We will use standard lexical scoping. It will be an error to define the same
  name twice in the same scope, or to reference an undefined name.
* A cleaner and more powerful way to override definitions in a script will be provided.
  This new mechanism
  will fix bugs that cannot be fixed in the old override mechanism, due to its funky implementation.
* The syntax of modules will be revised so that there is a formal parameter list
  for shape parameters as well as for value parameters.
  This will enable better error reporting, in conjunction with OEP6,
  which will deal more directly with error reporting.

We will **not break backward compatibility** with existing OpenSCAD scripts[*].
Instead, we will use some simple heuristics to detect whether a given script uses
the old syntax or the new syntax. A magic declaration of the syntax version will not
be required. New syntax scripts will be able to include old syntax scripts,
and vice versa.

[*] Probably there are rare edge cases that aren't backward compatible.
This proposal needs a more thorough review to discover and document or fix such edge cases.

This proposal works together with and is consistent with [[OEP4: Unwrap Operator]]
and [[OEP6: Better Error Reporting]].
It provides an alternative to some of the ideas in
[[OEP3: Function Values and Variable Scoping improvements]].