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
  the `include` statement. But that's not clearly documented either.
* The current script inclusion mechanism (`include` and `use`) works at the parsing level,
  as by textually replacing the `include` or `use` statement with the contents of the
  referenced file. This makes it impossible to do a proper job of error reporting.
  Errors in the included script are reported as if they actually occurred in the main script,
  with incorrect line numbers. It's impossible to correctly report reference errors in the
  included script (like, a reference to an undefined variable) because the scopes of the
  parent and included files aren't kept separate.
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
* The new script inclusion mechanism will keep the source code of the included script separate
  from the parent script for the purpose of error reporting, instead of mixing the sources together.
* A cleaner and more powerful way to override definitions in a script will be provided.
  This new mechanism
  will fix bugs that cannot be fixed in the old override mechanism, due to its funky implementation.
* The syntax of modules will be revised so that there is a formal parameter list
  for shape parameters as well as for value parameters.
  This will enable better error reporting, in conjunction with OEP6,
  which will deal more directly with error reporting.

With these changes, OpenSCAD will have a cleaner and more regular syntax.
It will follow simpler and more regular scoping rules, so the behaviour will
be more predictable to users. The mechanism for referencing external scripts
(currently `use` and `include`) will become more powerful. The new override
mechanism will be more transparent and predictable, and will also be more powerful.
If your code contains a bug (you mistyped a name, you supplied too few or too many
arguments to a function or module), then you are more likely to get an informative
error message that explains what you did wrong.

We will **not break backward compatibility** with existing OpenSCAD scripts[*].
Instead, we will use some simple heuristics to detect whether a given script uses
the old syntax or the new syntax. A magic declaration of the syntax version will not
be required. New syntax scripts will be able to include old syntax scripts,
and vice versa.

[*] Possibly there are rare edge cases that aren't backward compatible.
This proposal needs a more thorough review to discover and document or fix such edge cases.

This proposal works together with and is consistent with [[OEP4: Unwrap Operator]]
and [[OEP6: Better Error Reporting]].
It provides a fresh perspective on the problems that are described in
[[OEP3: Function Values and Variable Scoping improvements]].

## Entities and Definitions

OpenSCAD contains a real mishmash of different syntaxes for giving names to entities,
and for referencing named entities. All of this will be simplified and made consistent.
The existing language is broken down to reveal a number of different entity types:
* values
* functions
* shapes
* modules
* scripts
* ...

There is now a single namespace for all entity names, regardless of type,
and a consistent syntax for definitions of named entities:

    name = entity

Definitions can exist in nested scopes.
There is a top level global scope. There are local scopes inside of modules, functions
and list comprehensions.
Definitions in a local scope override definitions in an outer scope.
None of this is a change from the current language.
What's new is that defining the same name twice in the same scope is an error,
and referencing an undefined name is an error.

Each entity type represents a different 'universe'. Entities from different universes
can't be substituted for one another--that's just the way OpenSCAD works, and this OEP
doesn't try to change that. For example, values can be passed as arguments to functions,
but functions can't be passed as arguments to functions. We'd like to fix this, by merging
functions into the value universe, but that's the job for a different OEP. With this OEP,
we make this merging easier to do in the future by putting all entities into a single namespace,
and introducing a single consistent definition syntax, but that's as far as we go.

For each entity type, there is syntax for constructing new entities of that type.
This will all be made clear in the following sections.

### Values
Values are the entities that can be passed as arguments to functions.
What OpenSCAD calls 'variables' are in fact named values.

The constructors for values are expressions like sin(x), "abc" and [1,2,3].

What OpenSCAD users currently refer to as an assignment statement is
actually a value definition. The syntax and scoping rules for value definitions
will not change. For example,

    box_height = 40;
    label_text = "hello world";

### Functions
The new language introduces function literals, which represent anonymous functions,
and look like this:

    function(x,y) x > y ? x : y

The old syntax for function definitions doesn't work in the new language.
Instead, you write a function definition like this:

    max = function(x,y) x > y ? x : y;

With this new syntax, it will be trivial to merge functions into the value universe,
and allow function values to be passed as arguments to other functions.
But that's a separate change from the syntactic changes being proposed here.

### Shapes
A shape is a geometric object like a square or cube.
What's new is that shapes are now considered entities, and thus
it is possible to give them names, like this:

    unit_cube = cube([1,1,1]);
    snake = for (i = [0:10]) { translate([i,i,i])cube([2,2,2]); }

This doesn't appear to add much power to the language,
but local shape definitions could be quite handy within a module.
The main reason to do it is consistency: all entities can be given names.

### Modules
A module is a kind of function that maps a list of value arguments and a list of shape arguments
onto another shape. Here's an example of a module call:

    my_module(a, b){ cube([1,1,1]); }

In this module call, the inner argument list has two value arguments, 'a' and 'b',
while the outer argument list has one shape argument, a cube.

The old syntax for module definitions doesn't work in the new language.
Instead, the new language introduces a syntax for anonymous module literals,
and you can write module definitions like this:

    lineup = module(num, space){shape;}
    {
        for (i = [0 : num-1])
            translate([ space*i, 0, 0 ]) shape;
    }
 
The new language doesn't support `children(...)`. Instead, module literals have a second
formal parameter list for shape parameters. This is so that we have the ability to issue
error messages if too few or too many shapes are passed as arguments. We do this by
comparing the number of shape parameters actually passed to the formal parameter list.

If you want to reference all of the shape arguments as a single group,
then you use the unwrap operator (`&`) from [[OEP4: Unwrap Operator]].
For example,

    // rotate to other center point:
    rz = module(angle, center=undef){&all;}
    {
      translate(center)
        rotate(angle)
          translate(-center)
            all;
    }
In this example, `all` replaces a call to `children()`.

A module definition doesn't have to contain a module literal on the right side.
You can also do this:

    cuboid = cube;

### Scripts
A script is another kind of an entity: it is an external OpenSCAD script,
of the kind currently referenced using the `include` and `use` statements.

A script expression looks like this:

    import("MCAD/math.scad")

This returns a script entity. Note that this is a special form of the import function,
recognized at compile time, where the argument is a string literal,
and where the file extension is ".scad".
Other uses of the import function do not return a script entity.

A script can be given a name, which is useful if it is referenced multiple times:

    math = import("MCAD/math.scad");

You can use dot notation to reference top level definitions of any type within a script, eg:

    math.deg(math.PI / 2)

You can add all of the top-level definitions within a script to the current scope with the `use` command:

    use math;
    use import("MCAD/boxes.scad");

This adds all of the definitions, but does not execute any top level geometry commands within the script.

Some scripts contain top-level geometry. You can use such a script entity in any context requiring a shape: the script will be executed and the resulting geometry will be returned as a shape:

    translate([1,1,1]) import("examples/example001.scad");

Finally, you can customize a script by overriding some of its top level definitions, using a function call notation:

    tripod = import("examples/example017.scad");
    tripod(thickness = 10, total_height = 100);

### Other Entity Types
To be defined later.

## Implementation

These changes are primarily syntactic, and the biggest changes will be to the parser.
* A grammar will be defined that contains the union of the old syntax and the new syntax.
* The new parser will read an entire script file and return a parse tree. It will not
  process `use` and `include` statements.

Given a parse tree, the compiler will next examine it to see if it contains syntax that is specific to the old language, or syntax that is specific to the new language.
If the script contains both old and new syntax, then you get a compile error.
Otherwise, if it contains purely old syntax, then it will be compiled as an old-style script.
Otherwise, it will be compiled as a new-style script.

The following syntax can only occur in an old-style script:
* old-style function definitions: function name(args) = ...
* old-style module definitions: module name(args) ...
* old-style include statements: include <...>
* old-style use statements: use <...>

The following syntax can only occur in a new-style script:
* new-style function literals: function(args) ...
* new-style module literals: module(args) ...
* new-style use statements: use ... with no angle brackets

A script that contains neither old- nor new-style syntax will be interpreted as new-style.
Other than bugs, the main risk of backward compatibility issues comes from this situation,
but it's hard to come up with a realistic example where this would cause problems.
