# OEP5: Simplicity and Expressive Power

The twin goals of this project are:
 1. to make OpenSCAD easier to use;
 2. to make OpenSCAD more expressive and powerful, not by adding complexity and piling on features, but by making the core language simpler and more uniform, and by removing restrictions on how language elements can be composed together to create larger components.

To do this, we'll focus on improving OpenSCAD's abstraction mechanisms. In a programming language, abstraction mechanisms are the mechanisms used to define new things in terms of existing things. The specific improvements are:
* **everything is a first class value** <br>
  Any object can be passed as an argument to a function or returned as a result,
  including functions, shapes and modules.
* **unify groups with lists** <br>
  Now that shapes are values, it makes sense to unify groups (of shapes) and lists (of values)
  into a single data type. The syntax for constructing groups and lists will also be unified.
* **unified namespace** <br>
  OpenSCAD currently has three disjoint namespaces, for values, functions and modules.
  These will be collapsed into one namespace.
* **unified syntax for definitions** <br>
  There will be a single syntax for defining named objects, and it will work uniformly
  for all object types (including shapes).
  This replaces 3 separate syntaxes for naming values, functions and modules.
* **simple and regular scoping rules** <br>
  The scoping rules for named values are very complex, and are largely undocumented. We will fix the scoping rules, so that they are simple and predictable
  (lexical scoping), and so that the same rules apply uniformly to all names.
* **a better design for `include` and `use`**
* **better error reporting** <br>
  We'll now report errors if you accidently define the same name twice in the same scope,
  or refer to a name that isn't defined, or pass the wrong number of arguments
  to a function or module. Errors detected in an external library script will have the
  correct file name/line number.

This project requires changes to syntax, and the deprecation of some existing syntax, but this will be done:
* without breaking backward compatibility with existing source code. The old syntax will still work,
  but you'll have access to new language features and improved semantics if you upgrade your script
  to use the new syntax, which won't be difficult.
* without changing the essential character of OpenSCAD syntax that users have grown familiar with.

All of the new value types (function values, etc) will be printable using `echo`. Eg, echoing a function prints a function literal (as valid OpenSCAD source code). Debugability is a goal.

This is a large project that will be split into six phases:

1. **Unified Naming** <br>
   We unify the namespaces, fix the scoping rules,
   and introduce a unified syntax for definitions.
   The mechanism for referencing library files (`include` and `use`)
   is redesigned to fix lexical scoping violations, and support qualified references.
   New syntax:
   * unified definition syntax: `name = entity;` and `let (name=entity)...`
   * anonymous function: `function(`*parameters*`)` *expression*
   * anonymous module: `module(`*parameters*`)` *statement*
   * contents of a library file: `package("MCAD/math.scad")`
     * `use `*package*`;` &mdash; import top-level names into current scope
     * *package*`.`*identifier* &mdash; qualified reference to a top-level name
     * *package*`;` &mdash; evaluate top-level geometry
     * *package*`(`name1=val1,...`)` &mdash; customize by overriding top-level definitions,
       yielding a new package

   We will split the grammar into "old syntax" and "new syntax",
   and automatically detect which syntax is being used.
   This phase is the only one where we can make non-backward-compatible changes
   to the interpretation of existing syntax: the change only affects source
   files using the new syntax.
   Candidates for breaking changes:

   1. A `for` statement does not package its results into a group.
      Instead, it inserts the shapes it generates into the surrounding group.
      Same as OEP2, no implicit union for `for`.

2. **Function are Values** <br>
   Functions are first class values: they can be passed as arguments, returned as results.
   Function values are closures, and can be printed using `echo`.
   Better support for functional programming & 3rd party functional programming libraries.
   New syntax:
   * f(x)(y) &mdash; because functions can return functions
   * function literals are expressions
   * `λ` expressions
   * `if` expressions

3. **Shapes are values**
   * Shapes can be bound to names.
   * Functions can take shapes as parameters, return them as results.
   * Shape values can be printed using `echo`; output is source code, like "Display CSG Tree...".
   * Automatic conversion of modules with no outer parameters (eg, `cube`)
     to function values, in expression contexts.
   * Lists & groups are unified, semantically. Groups are just lists of shapes,
     and support all of the list operations.
     Eg `for (s = children()) ...`
   * new syntax:
     * shape expressions are statements. (names, function calls)
     * Maybe support `difference(first) rest` as an alternate syntax.

4. **Generalized List Notation** <br>
   The `[...]` syntax for constructing lists
   will be generalized so that it has the same expressive power
   as the `group(){...}` syntax for constructing groups of shapes.
   The old group syntax can't be made to work in an expression context,
   so it will be deprecated (once modules are deprecated).

5. **Functors** <br>
   Functors are functions that support the invocation syntax of modules:
   eg `scale(s) translate(t) cube(c)`. Other than the invocation syntax,
   they are functions, that can take any types of values as arguments, return
   any type of value as a result. 
   Modules remain in the language, but they are deprecated, and are not values.
   (Functor literals and functor calls are expressions, and work anywhere.
   By contrast, module definition & instantiation syntax only works at the statement level,
   not at the expression level.)
   Users can replace existing module definitions with either function or functor definitions,
   as desired.
   
   New syntax:
   * functor literals: `functor(`*parameters*`)` *final-parameter* *expression*
   * functor calls are expressions: ftor(a,b) c
   * Module names are automatically converted to either function or functor values
     in expression contexts.
   * New built-in functors to support list transformations & functional programming: `map` and `reduce`.

6. **Packages are Values** <br>
   We introduced packages at stage 1 for referencing external library files.
   For consistency and completeness, packages should be first class values.
   We introduce a package literal syntax:

    package{ a=42; s="hello"; }

   The inside of a package literal is any statement list that could appear at the top level.
   Package values are very useful for geometric modelling:
   * They can encapsulate a set of parameters for defining a model,
     and organize those parameters in a hierarchy,
     using dotted names like `model.component.subcomponent.param`.
   * They can encapsulate a model's geometry together with its parameters, so that functions
     can render a model's geometry and query its parameters using the same value.

# Phase 1: Unified Naming
# Phase 2: Functions are Values

We've discussed elsewhere the usefulness of first class functions for geometric modelling.
It has come up in the context of generalized extrusion;
see [[OEP1: Generalized extrusion module]]
and [[OEP3: Function Values and Variable Scoping improvements]].

In Phase 1, we overcame the principal barriers to making this possible.
We put function names and value names into a single namespace,
and introduced the syntax for function literals.
Now we need to finish the job.

## Technical requirements for treating functions as values

Functions are **first class values**: they can be passed as arguments, returned as results.
This means function literals are promoted to expressions in the grammar.

Function values are **closures**.
A function literal can 'capture' a local variable from an enclosing function,
and preserve the value of this local variable after the inner function value
has been returned by the outer function. Here's a pretty synthetic example:

    add = function(x) function(y) x + y;

So `add(2)` returns a function that adds 2 to its argument.
Eg, `add(2)(3)` returns `5`.

Function values are **printed as source code** that reconstructs
the original function.
* Primitive functions like `sin` are printed as their names.
* User-defined functions are printed as function literals.
  If the function is a closure that has captured the values of local variables
  from a surrounding scope, then a `let` expression containing the captured bindings
  precedes the function literal. For example, from the previous example, the function
  returned by `add(2)` might be printed as `let(x=2)function(y)x+y`.
* Recursive functions must be printed correctly (don't go into an infinite loop by
  traversing a cyclic data structure). Probably the function value will contain
  a reference to its original syntax tree.

## Social implications of treating functions as values

Once we do this, then we open ourselves up to the world of higher order functional
programming, and all of the useful idioms associated with that.
(A "higher order function" is a function that takes one or more functions as arguments.)
This will lead to people writing 3rd party functional programming libraries,
and people attempting to use those libraries.

The two most popular and useful of the higher order functions are 'map' and 'reduce'.
Even people who aren't functional programmers may have heard of Google's map/reduce technology.
So these names may already be familiar. I propose to define `map` and `reduce` in a library.

    // MCAD/functional.scad

    map = function(f, list) [for (i=list) f(i)];

    reduce = function(f, z, list, i=0)
      len(list) == 0 ? z : reduce(f, f(z, list[i]), list, i+1);

[This is the best we can do in phase 2. In phase 5, I'll argue that `map` and `reduce`
are more convenient if defined as *functors*.]

When using these functions, you are typically using function literals
for the first argument. For example,

    // add up a list of numbers
    sum = function(list) reduce(function(x,y)x+y, 0, list)

The keyword `function` is quite verbose in this context.
Other functional languages let you use `λ` or `\` as a shorter alternative.
So that's what I propose.

    // add up a list of numbers
    sum = λ(list) reduce(λ(x,y)x+y, 0, list)

Most functional programming languages use `if`..`then`..`else`..
as the syntax for conditional expressions.
This is often easier to read than ..`?`..`:`..,
especially for large functions.
So I propose to add this syntax:
> *expr* ::= `if (`*expr*`)` *expr* `else` *expr*

In summary, here's some additional syntax that I propose
to provide better support for functional programming:
   * `λ` expressions
   * `if` expressions

# Phase 3: Shapes are Values
# Phase 4: Generalized List Notation

OpenSCAD statement lists are actually a very sophisticated syntax for constructing groups of shapes.
* A `for` statement adds a variable number of shapes to the group you are constructing, adding 0 or more shapes at each iteration. (Assuming OEP2.)
* An `if` statement adds a variable number of shapes to a group you are constructing, using conditional logic.
* You can conveniently interleave definitions and shape-generating statements.

But statement syntax is not available inside of expressions.
And our current list comprehension syntax is much less expressive.

The goal of Generalized List Notation is to extend list expressions
so that they have the combined power of list comprehensions and statement syntax.

The new list syntax is a strict superset of the old list syntax.
It is fully upward compatible.
A *list* expression now has the form
> *list* ::= `[]` | `[`*generator-list* `,`? `]` <br>
> *generator-list* ::= *generator* | *generator-list*`,` *generator*

Note the optional trailing `,`: `[a,b,c]` and `[a,b,c,]` are equivalent.

A *generator* is a special kind of phrase that appears in *list* expressions.
A *generator* specifies zero or more list elements to be added to the list.
> *generator* ::= *expression* <br>
> *generator* ::= `&`*expression* <br>
> *generator* ::= `*`*generator* <br>
> *generator* ::= `!`*generator* <br>
> *generator* ::= `#`*generator* <br>
> *generator* ::= `%`*generator* <br>
> *generator* ::= `for (`*name*`=`*expression*`)` *generator* <br>
> *generator* ::= `if (`*expression*`)` *generator* <br>
> *generator* ::= `if (`*expression*`)` *generator* `else` *generator* <br>
> *generator* ::= `let (`*definition-list*`)` *generator* <br>
> *generator* ::= *name* `=` *expression* <br>
> *generator* ::= `{`...`}` <br>

When an *expression* is used as a generator, the single value it returns
is added to the list. There are no user-defined generator abstractions.
Instead, the unwrap operator `&` is used to unwrap a list value returned
by an expression, and add all of the contained elements to the list
being constructed.

Since we have decided to unify groups and lists,
the `*` `!` `#` and `%` operators need to be available in lists.

The `for`, `if` and `let` generators are familiar from list comprehensions.
The `if` generator now has an optional `else` clause.

A definition is a generator. It doesn't generate any elements, instead it
introduces a local definition whose scope is the remainder of the generator-list.

The `{...}` generator adds zero or more elements to the list being constructed.
Like a C compound statement, it's not much use at the top level, but it is
very useful when combined with `if` and `for`.

I will give two accounts of the syntax of `{...}` generators.
The first is:
> *generator* ::= `{}` | `{`*generator-sequence* `;`? `}` <br>
> *generator-sequence* ::= *generator* | *generator-sequence*`;` *generator*

Note the optional trailing `;`: `{a;b;c}` and `{a;b;c;}` are equivalent;
both add 3 elements to the list under construction.

The above account only includes "modern" syntax; it doesn't include
backward-compatibility syntax. Here is the second account:
> *generator* ::= `{` *statement-list* `}`

In other words, `{...}` is just a traditional OpenSCAD compound statement.
This version of the syntax doesn't include the provision for dropping the
final `;`, but it does include two things:
* module invocations
* `if (`*expression*`)`*expression`; else `*generator*

The second item shows that, for backwards compatibility, we allow a `;`
to precede an `else`.

For example, `{a;b;c}` is a generator that adds 3 elements to the list.
When combined with `for`,

    for (i=L) {
        a(i);
        b(i);
        c(i);
    }

is a generator that adds 3 elements for each member of `L`.

This combination (a `for` generator combined with a `{}` generator)
eliminates the need for `flatten` in a lot of code that produces arguments
for `polyhedron`. For example:

    r = 10;
    h = 20;
    w = 2;
    s = 2;
    step = 4;
    vertices = [for (a=[0:step:360]) {
      [r*cos(a), r*sin(a), 0];
      [r*cos(a), r*sin(a), h + s*sin(a*6)];
      [(r-w)*cos(a), (r-w)*sin(a), h + s*sin(a*6)];
      [(r-w)*cos(a), (r-w)*sin(a), 0];
    }];
    nv = 4*360/step;
    indices = [for (a=[0:360/step]) {
      [(4*a+0)%nv, (4*a+1)%nv, (4*a+5)%nv, (4*a+4)%nv];
      [(4*a+1)%nv, (4*a+2)%nv, (4*a+6)%nv, (4*a+5)%nv];
      [(4*a+2)%nv, (4*a+3)%nv, (4*a+7)%nv, (4*a+6)%nv];
      [(4*a+3)%nv, (4*a+0)%nv, (4*a+4)%nv, (4*a+7)%nv];
    }];
    polyhedron(vertices, indices);

# Phase 5: Functors
# Phase 6: Packages are Values

We introduced packages at stage 1 for referencing external library files.
For consistency and completeness, packages should be first class values.
We introduce a package literal syntax:

    package{ a=42; s="hello"; }

The inside of a package literal is any statement list that could appear at the top level.
To summarize, a package is a sequence of definitions and geometry expressions.
A package can either be loaded from a `*.scad` file, or written as a literal expression.

Technically,
* A package expression like `package("MCAD/math.scad")` or `package{foo=42;}`
  denotes a *package entity* which is not a value.
  This is basically a compile time constant, where the compiler knows all of the
  names defined by the package at compile time.
* A package entity can be bound
  to a name using a definition without losing its identity.
  Eg, `math=package("MCAD/math.scad")`.
* The argument to `use` is required to be a package entity. It isn't a general expression.
  Eg, `use math;`.
* If a package entity is used in an expression context, then it is automatically
  converted to a package value. This conversion to a value is the new thing added
  in Phase 6.
* When dot notation is applied to a package value (`PkgExpr.ID`),
  then the entity bound to `ID` is also converted to a value
  (it loses its special powers as an entity).
* Also, package values must be printable using `echo`, as OpenSCAD source code.

Package values are very useful for geometric modelling:

   1. If a model contains a large number of parameters, then these parameters can be grouped
      into a package hierarchy, and referenced like this: `model.component.subcomponent.height`.
      The modules for such a model can have shorter parameter lists, with package parameters
      instead of long lists of numeric parameters.
   2. A package can encapsulate both the geometry of a model, and its parameters, in a single value.
      So, using a package value, you can both render the model's geometry, and query its parameters.
      And you can clone the model with altered parameters. This leads to a nice style of programming.
      Furthermore, all of the OpenSCAD models on Thingiverse are already structured like this,
      as package files.

Programming with package values might superficially resemble object oriented programming,
but in fact, it is much simpler.
* First, OpenSCAD remains a declarative language.
  By contrast, in OOP, there are objects with state, which update their state in response to messages.
  This means you have to understand object identity: there can be two objects with the same state
  but different identities, which might be updated differently in the future.
  This leads to two different kinds of equality, for which there are typically at least two
  different equality operators.
  To understand an object, you have to know who 'owns' it, who holds its object reference,
  and who might be updating it in the future.
* OOP languages typically have a distinction between classes and instances, which we don't need here.
  We don't need inheritance or delegation.
* To understand a package value is very simple: you print it using `echo`,
  and everything needed to understand the package is printed as OpenSCAD source code.
  There is no hidden or extra information needed to understand it, such as object identity,
  or the complex inheritance relations between classes in a class hierarchy.
* In OOP languages, you generally cannot print an object like this.
  One barrier is the existence of cyclic data structures, which are impossible in OpenSCAD.

-------------------------------------
-------------------------------------
-------------------------------------

# Previous Drafts, Soon to be Deleted

-------------------------------------
-------------------------------------
-------------------------------------

# Phase 1: Unified Naming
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
  a script. Definitions in the main script can be overridden from the command line,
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

We can solve these problems with new syntax and new scoping rules.
The primary ideas are:
* Use a single namespace for all named entities.
* Use a single consistent syntax for defining all named entities.
  The syntax is: "name = entity;". Since this syntax is now used as well for function and module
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

We will **not break backward compatibility** with existing OpenSCAD scripts.
Instead, we will use some simple heuristics to detect whether a given script uses
the old syntax or the new syntax. A magic declaration of the syntax version will not
be required. New syntax scripts will be able to include old syntax scripts,
and vice versa.

This proposal works together with [[OEP4: Unwrap Operator]]
and [[OEP6: Better Error Reporting]].
It provides a fresh perspective on the problems that are described in
[[OEP3: Function Values and Variable Scoping improvements]].

## Entities and Definitions

OpenSCAD contains a real mishmash of different syntaxes for giving names to entities,
and for referencing named entities. All of this will be simplified and made consistent.
The existing language is broken down to reveal five different entity types:

 1. values
 2. functions
 3. shapes
 4. modules
 5. scripts

There is now a single namespace for all entity names, regardless of type,
and a consistent syntax for definitions of all named entities:

    name = entity;

OpenSCAD is a "functional" or "declarative" language.
The meaning of a definition is that the name on the left is interchangeable with the expression on the right. So after writing

    pi = 3.1416;

then `pi` and `3.1416` are interchangeable, everywhere that the definition for 'pi' is in scope.
Note that 'pi' is a constant. It is not a 'variable' in the Python or Javascript sense:
its value cannot change. Similarly, after writing

    unit_cube = cube(1);

then `unit_cube;` and `cube(1);` have the same meaning.

OpenSCAD now has a simple static type system, with 5 entity types. The purpose is to impose the same
restrictions that OpenSCAD has always imposed. Given the above definitions, `pi` is a value,
and can only be used in value contexts (eg, as an argument to a function), while `unit_cube`
is a shape, and can only be used in shape contexts (so it can't be passed as an argument to
a function, you'll get a compile time type error). This OEP has stimulated a discussion about
removing some of the type restrictions, but we don't deal with those ideas here.

Definitions exist in nested scopes. Definitions in an inner scope shadow definitions
inherited from a surrounding scope.

1. There is a "builtin" scope, containing all of the value, function and module names
   that are built in to the language. For example, "sin" is a builtin function, and
   "cube" is a builtin module. OpenSCAD also has reserved words like "function" and "if",
   which are not identifiers, and are not considered to be named entities.
2. At the top level of each script (OpenSCAD source file) is a global scope, which is nested inside
   of the builtin scope.
3. There are local scopes inside of `{...}` statements and `let` expressions.
   The formal parameter lists of functions and modules also introduce local scopes.

These are the same rules used by the current language.
But there are some new restrictions:
* Defining the same name twice in the same scope is an error.
* Referencing an undefined name is an error.

For each entity type, there is syntax for constructing new entities of that type.
This will all be made clear in the following sections.

### Values
Values are the entities that can be passed as arguments to functions.
What OpenSCAD calls 'variables' are in fact named values.

The constructors for values are expressions like sin(x), "abc" and [1,2,3].

What OpenSCAD users currently refer to as an assignment statement is
actually a value definition. The syntax for value definitions
does not change. For example,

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

    unit_cube = cube(1);
    snake = for (i = [0:10]) { translate([i,i,i]) cube(2); };

At first glance, this doesn't add much power to the language,
but local shape definitions are actually quite useful within modules,
especially in conjunction with the new features described below
(group operations and explicitly named shape parameters).
The main reason to do it is consistency: all entities can be given names.

#### Groups
A group is a list of geometric objects. Groups are a special kind of shape. Groups are to shapes as lists are to values.

The basic syntax for constructing a group is the `group` module. This is a group of two shapes:

    group() { cube(20,center=true); translate([0,0,10]) sphere(10); }

The `for` module returns a group, with each iteration adding elements. Here's a group of 3 shapes:

    for (i=[1:3]) translate([i,i,i]) cube(2);

Currently, every user defined module returns a group. It is only primitive modules like `cube` that return a non-group. You can see this in OpenSCAD by playing with "Display CSG Tree...".

When a group is passed as an argument to a module that expects a primitive shape, it is converted to a primitive shape by an implicit union.

All of this is existing functionality. There's not much you can do with groups, right now, except pass them as arguments to modules.

I propose to add some operations on groups, which will extend the range of things you can do in a module.
* `isgroup(S)` returns true if shape S is a group, otherwise false.
* `grouplen(G)` returns the number of elements in G.
* `G[i]` returns the i'th element of group G.
* `for (sh=G) ...` lets you directly iterate over a group. The variable `sh` is a shape variable,
  in this context.

A group can contain nested subgroups, forming a tree of shapes. Using these operations,
you can traverse a tree of shapes.

### Modules
A module is a kind of function that maps a list of value arguments and a list of shape arguments
onto another shape. Here's an example of a module call:

    my_module(a, b, c){ cube(1); }

In this module call,
the inner argument list is delimited by parentheses, and has two value arguments, 'a' and 'b',
while the outer argument list is delimited by braces, and has one shape argument, a cube.

The old syntax for module definitions doesn't work in the new language.
Instead, the new language introduces a syntax for anonymous module literals.

Consider this old-style module definition:

    module add_wings(span) {
        translate([-span,0,0]) children(1);
        children(0);
        translate([span,0,0]) children(1);
    }

The new language doesn't support `children(...)`. Instead, module literals have a second
formal parameter list, which lets you give a name to each shape parameter.
So `add_wings` is written like this:

    add_wings = module(span){body;wing} {
        translate([-span,0,0]) wing;
        body;
        translate([span,0,0]) wing;
    };

The named formal parameters make the code easier to read.
But primarily, this gives us the ability to issue
error messages if too few or too many shapes are passed as arguments. We do this by
comparing the number of shape arguments actually passed to the formal parameter list.
For example, if you call `add_wings` with more or less than two shape arguments, you'll get an error.

A module can have a variable number of shape parameters.
The `&` operator from [[OEP4: Unwrap Operator]]
is used to specify a final formal parameter that matches all of the remaining shape arguments,
and collects them into a group.
The new language doesn't support `$children`. Instead, you apply `grouplen` to one of the
shape parameters. Consider this module using the old syntax:

    module elongate() {
        for (i = [0 : $children-1])
            scale([10 , 1, 1 ]) children(i);
    }

This is written as follows using the new syntax:

    elongate = module(){&all} {
        for (i = [0 : grouplen(all)-1])
            scale([10 , 1, 1 ]) all[i];
    };

A module definition doesn't have to contain a module literal on the right side.
You can also do this:

    cuboid = cube;
    cuboid([1,2,3]);

### Scripts
A script is another kind of an entity: it is an external OpenSCAD script,
of the kind currently referenced using the `include` and `use` statements.

A script expression looks like this:

    script("MCAD/math.scad")

This returns a script entity. The argument must be a string literal,
since we process scripts at compile time.

A script can be given a name, which is useful if it is referenced multiple times:

    math = script("MCAD/math.scad");

You can use dot notation to reference top level definitions of any type within a script, eg:

    math.deg(math.PI / 2)

You can add all of the top-level definitions within a script to the current scope with the `use` command:

    use math;
    use script("MCAD/boxes.scad");

This adds all of the definitions, but does not execute any top level geometry commands within the script.

Some scripts contain top-level geometry. You can use such a script entity in any context requiring a shape: the script will be executed and the resulting geometry will be returned as a shape:

    translate([1,1,1]) script("examples/example001.scad");

Finally, you can customize a script by overriding some of its top level definitions, using a function call notation:

    tripod = script("examples/example017.scad");
    tripod(thickness = 10, total_height = 100);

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
* script("...")

A script that contains neither old- nor new-style syntax will be interpreted as new-style.

If a new-style script references an old-style script, then:
* The old script has 3 namespaces, for values, functions and modules.
* The same name could be defined twice. Let's suppose there is a value and a function with the same name X.
* It's an error if the new-style script attempts to reference `X` directly using dot notation, because X is multiply defined.
* If a new-style script `use`s an old-style script, then multiply defined names are skipped, and warnings are issued.

If an old-style script `use`s or `include`s a new-style script, then:
* The new script has only 1 namespace, for the 5 kinds of entities.
* Old-style scripts do not support shape and script definitions.
* Therefore, shape and script definitions are skipped; they are not added to any of the old script's 3 namespaces.

# Appendix: OpenSCAD2--Everything Is A Value

This appendix is *not* part of OEP5.
Instead, it is a series of ideas for transforming the OEP5 into a more generalized and powerful
programming language, where everything except for Script entities is a first class value.
Backwards compatibility (I claim) is still possible.

The exposition proceeds by stepwise refinement, in the order that I had the ideas.
So the design keeps changing, right until the end.

At the end, I recast what came before as OpenSCAD2, and describe a 5 stage plan
for implementing it.

## Functions as Values
We've discussed elsewhere the idea of turning functions into first class values.
It has come up in the context of generalized extrusion.

This OEP overcomes the principal barriers to making this possible.
It puts function names and value names into a single namespace.
And it introduces function literals.

Ah, but once we do this, then we open ourselves up to the world of higher order functional
programming, and all of the useful idioms associated with that.
(A "higher order function" is a function that takes one or more functions as arguments.)

I'm going to propose a very small set of extensions along these lines.
The two most popular and useful of the higher order functions are 'map' and 'reduce'.
Even people who aren't functional programmers may have heard of Google's map/reduce technology.
So these names may already be familiar. I propose to add `map` and `reduce` to
the set of predefined functions.

    map = function(f, list) [for (i=list) f(i)];

    reduce = function(f, z, list, i=0)
      len(list) == 0 ? z : reduce(f, f(z, list[i]), list, i+1);

When using these functions, you are typically using function literals
for the first argument. For example,

    sum = function(list) reduce(function(x,y)x+y, 0, list)

The keyword `function` is quite verbose in this context.
Other functional languages let you use `λ` or `\` as a shorter alternative.
So that's what I propose.

    // add up a list of numbers
    sum = λ(list) reduce(λ(x,y)x+y, 0, list)

## Programming with Modules and Groups
These language extensions make groups (of shapes) as powerful as lists (of values).
Consider that there are several built-in operations that take lists of lists of numbers as arguments:
eg, polyhedron and search.
Perhaps, with these more powerful groups, we will start writing modules that operate on groups of groups of shapes,
or on trees of shapes.

If this idea takes off, then developers will become more aware of the circumstances in which
OpenSCAD generates groups, and they will want more control over this.
Right now, every user defined module returns a group. It is only primitive modules, like `cube`,
which return non-groups.
I think we should provide an ability for user-defined modules to return a non-group.
The syntax is open for discussion. However, I'd like to open this discussion with a proposal.
Given this definition,

    mycube = module(x){} cube(x);

then `mycube(2)` will return `cube(2)` (that is, it will not return a group containing a cube).

This issue is fully resolved later, in Generalized List Notation.

## Functions that take Shape as Arguments
The OEP5 introduces isgroup(Shape) and grouplen(Group).
These are operations that take a shape as an argument, and return a value.

First, what does the syntax look like for passing a shape as an argument?

The easy case was given in the OEP5: you can pass an identifier as an argument,
if the identifier is a shape name. Now let's look at some funkier cases:

    isgroup(cube(1)) == false
    isgroup(union(){cube(x);sphere(y);}) == false
    isgroup({
      cube(x);
      sphere(y);
      for (i=list) cube(i);
    }) == true

The point of this is just to drive home that OEP5 has 'shape expressions',
and the syntax is moving away from being strictly C-like.

Second, what are these things? They are not functions, nor are they modules.

Maybe `isgroup` and `grouplen` are reserved words.

Suppose a user wants to define an operation called `gdepth`,
which takes a group as an argument, and returns the maximum depth of the tree?
Well, it can't be done unless we extend the language.

Okay, let's introduce a conservative extension, and allow functions to take shapes
as arguments. We won't do the radical thing, which is to erase the distinction between
shapes and values, and just consider shapes to be values. Instead, we'll keep that
type distinction, but we will allow a one-way automatic conversion from shapes to values,
so that there are 'shape values' in the value universe. But you still won't be able to
write a function call in a shape context, eg at the top level of a script,
even if that function return a shape value.
I'm saving this more radical extension until later, because it has *consequences*.

So with this conservative extension, `isgroup` and `grouplen` are just builtin functions.
And you can do this:

    gdepth = function(shape)
      isgroup(shape)
      ? 1 + listmax([for (i=[0:grouplen(shape)-1]) gdepth(shape[i])])
      : 0;
    listmax = function(list,i=0,n=0)
      i == len(list) ? n : max(n, listmax(list, i+1, max(list[i], n)));

Actually, screw that. If shape values are part of the language, then all of the primitive
operations on lists should be overloaded to also work on group values.
For example, len(group) is the number of shapes in a group.
The function `islist(x)` will return true for both groups and lists.
Now we can write generic functions that are polymorphic across lists and groups.
Combined with our functional programming extensions, we get:

    depth = λ(x)
      islist(x)
      ? 1 + reduce(max, 0, map(depth, list))
      : 0;

## Functions that return Shapes as Results
A function call that returns a shape as a result
is now allowed to be used in a shape context.
The two entity types Value and Shape are merged into one.
Shapes are now values. Functions are also values.
Keep in mind that modules are still, at this point, in their own universe.

Since OpenSCAD is dynamically typed with respect to values,
this means we won't know until runtime if a given function call,
used in a shape context, actually resolves to a shape.
A run-time error would need to be reported, otherwise.

There are a bunch of primitive modules that have value arguments,
but no shape arguments. Examples include `cube`, `sphere`, `cylinder`,
and so on. These can now be converted to functions, with no effect on
the syntax of how they are called. The benefit is that you can now
treat them as values and pass them as arguments to `map`, and so on.
(Primitives like `union`, `translate`, etc, are still modules.)

Consider

    map(cube, [1,2,3,4,5])

This returns a list of cubes (not a group of cubes).
What happens if you use a list of shapes in a shape context?
Obviously, it should work.
There is a runtime error if any of the list elements
are not shapes (or lists of shapes, recursively).

## Unifying Lists and Groups
At this point, there is so little semantic difference between groups and lists
that they might as well be unified into a single data type.
So let's do that.

To review, we have so far reduced OEP5 to 3 entity types:
* Values (which includes shapes and functions; groups are now lists)
* Modules
* Scripts

Modules still have all of their funky syntax.

## What To Do about Modules

If you are defining a new shape operation,
you no longer have to write a module, if you don't want to.
You have a choice, you can write a function instead.
Instead of calling your shape operation as

    my_module(a,b){cube(x);sphere(y);}

you could instead use

    my_shape_function(a,b,[cube(x),sphere(y)]);

But there is a tradeoff, because modules have two syntactic advantages over functions.

(1) Modules have two argument lists, and this can make nested module calls look very pretty.
Compare this:

    scale([0.5,1,1.5])
      rotate([45,45,45])
        translate([10,20,30])
          cube(10);

to this:

    scale([0.5,1,1.5],
      rotate([45,45,45],
        translate([10,20,30],
          cube(10))));

In the second case, you have nested argument lists, and you have to count to determine the correct number of closing parentheses. This feature (of modules) is very similar to a syntactic feature of most functional programming languages called "currying".

(2) Modules have this very sophisticated syntax for constructing groups of shapes in their second argument list. A `for` statement adds a variable number of shapes to the group you are constructing, adding 0 or more shapes at each iteration. An `if` statement adds a variable number of shapes to a group you are constructing, using conditional logic. You can conveniently interleave definitions and shape-generating statements. By contrast, our current list comprehension syntax is much more limited, much less expressive, and not fully compatible.

I am going to separate out these issues into two orthogonal new features:
* A "functor" is a new kind of function with two argument lists.
  Functors are generalized modules.
  They replace modules, and are also first class values.
* I'm going to unify our list syntax and our group syntax into a combined syntax with the power of both.
  This new generalized list syntax can of course be used in conjunction with functors.

## Functors are Generalized Modules

In several branches of mathematics, and in a number of programming languages, a "functor"
is a fancier, higher order, or more abstract kind of function. The exact definitions vary.

In OpenSCAD, a functor is a kind of curried function where the final argument is written after the primary argument list. A typical invocation is `ftor(a,b) c`. Functors are first class values, and there are no restrictions on the types of the arguments and return values. Syntactically, though, the syntax of functor calls is designed to be backwards compatible with OpenSCAD module invocations. A chain of functor calls is right associative, so that

    ftr1(a,b) ftr2(c,d) ftr3(e,f) g

is grouped as

    ftr1(a,b) (ftr2(c,d) (ftr3(e,f) g))

Naturally, the plan is to replace all of the built-in OpenSCAD modules with either functions or functors, depending on how they are called. The transformation modules will be converted to functors, thus, as expected, you can write this:

    scale([0.5,1,1.5])
      rotate([45,45,45])
        translate([10,20,30])
          cube(10);

The map and apply functions defined earlier are actually more convenient if defined as functors, with the final argument being the list. This makes it more convenient to chain together a sequence of list transformations.

The new language syntax will not support modules, per se. Instead, when converting from old to new OpenSCAD syntax, you'll convert each module to either a function or a functor.

[So, what happens when a new syntax script includes an old-syntax script, and picks up some module definitions? If a user defined module contains no reference to `children()`, maybe it is converted to a function, otherwise it is converted to a functor. There is a hack to make functor calls work if the final argument is missing: the final argument is implicitly assumed to be an empty list.]

Here's the elongate module, rewritten as a functor:

    elongate = functor() shapes
        [for (s = shapes)
            scale([10, 1, 1]) s];

Notice how easy it is to iterate over the children? No more `for (i=[0:$children-1]) children(i)`.

Note that the final formal parameter is written *after* the main parenthesized parameter list,
so that the formal parameters are written using the same syntax as a functor call.

This is consistent with the way that curried functions are defined in functional languages like Haskell, F#, etc. In fact, I can transliterate `elongate` into F#, and the code is nearly identical:

    elongate = fun() shapes ->
        [for s in shapes ->
            scale([10, 1, 1]) s];

Generally speaking, if a module has a fixed number of shape parameters, or no shape parameters,
you will convert it to a function, while if it has a variable length list of shape parameters,
then you will convert it to a functor.

The `difference` module makes more sense if the arguments are passed differently:

    difference(first) rest

## Generalized List Syntax

The top level syntax of an OpenSCAD script hasn't changed: it is still a *statement-list*.
But we can say that there is an implicit `[{`...`}]` surrounding a script that converts it into a list literal: that's what produces the top-level list when OpenSCAD generates the CSG tree.

With this understanding (that an OpenSCAD script is actually a list literal), we can now state that brace notation (compound statements) only occur in the context of a *generator* within a list literal.

In the old syntax, it was legal to write:

    union() { cube(a); sphere(b); }

That's not legal syntax anymore. `union` is now a functor, and the final argument of a functor is required to be an ordinary expression. A compound statement is not an expression. So you need to write a list literal instead:

    union() [cube(a), sphere(b)]

or

    union() [{
        cube(a);
        sphere(b);
    }]

And this is a deliberate design decision. The old language, with groups and modules, was vague about when groups got generated, and the programmer didn't have much control over this. The new language, with lists and functors, is very precise: lists are generated when `[...]` syntax is used. So there is now a semantic difference between these two functor calls:

    translate(v) cube(a)
    translate(v) [cube(a)]

The first functor call passes a primitive shape as the final argument, while the second passes a list of one element. Similarly, when you write your own functor definition, you have a choice about whether it returns a list or it returns a non-list, and the difference is clear in the syntax. (In the old language, a module call *always* returns a group.)

Here's another example, of `intersection_for` from the old language:

    intersection_for(n = [1 : 6])
    {
        rotate([0, 0, n * 60])
        {
            translate([5,0,0])
            sphere(r=12);
        }
    }

In the new language, this is written as:

    intersection()
      [for (n = [1 : 6])
        rotate([0, 0, n * 60])
          translate([5, 0, 0])
            sphere(r=12)]

`intersection` is now a functor whose final argument is a list of shapes. In the example, the list is constructed explicitly as a list comprehension, using `for`. It all works out nicely.

## Other Changes

Within a statement list, a `for` statement behaves like a generator, in that all of the list elements that it generates are added to the surrounding list literal. This is so that `for` behaves consistently in statements and in list comprehensions. Previously, a `for` statement returned a group, which necessitated the invention of `intersection_for`. This change in behaviour only happens in the new syntax, it does not happen in the old syntax -- this is to preserve backward compatibility. This change was first proposed in OEP2.

## Phased Implementation
OpenSCAD2 is the new language described by this appendix.
It's a large set of changes, so we need a phased implementation.

1. The first phase must be to unify the namespaces, and fix scoping rules.
   This is a simplified subset of OEP5:
   * no support for named shapes
   * we won't radically change modules by introducing that funky {a;b;c} formal parameter list. Instead, we will keep children() and $children.
   * No new operations on groups.

   This makes it easier for people to upgrade their code to the new syntax.
   This is the phase where we split the grammar into "old syntax" and "new syntax",
   and automatically detect which syntax is being used.
   This phase is the only one where we can make non-backward-compatible changes
   to the interpretation of existing syntax: the change only affects source
   files using the new syntax.
   Candidates for breaking changes:

   1. A `for` statement does not package its results into a group.
      Instead, it inserts the shapes it generates into the surrounding group.
      Same as OEP2, no implicit union for `for`.

2. Functions become first class values. Better support for functional programming.
   `λ`, `if` expressions. 3rd party functional programming libraries.

3. Shapes become values.
   * Shapes can be bound to names.
   * Functions can take shapes as parameters, return them as results.
   * Maybe support `difference(first) rest` as an alternate syntax.
   * Automatic conversion of modules with no outer parameters (eg, `cube`)
     to function values, in expression contexts.
   * Lists & groups are unified.
     Eg `for (s = children()) ...`

4. Generalized list notation

5. Functors.
   Modules remain in the language, but they are deprecated, and are not values.
   Functors are added, and they are values.
   Automatic conversion of module names to either function or functor values
   in expression contexts.
   New built-in functors to support list transformations & functional programming: `map` and `reduce`.

## Conclusions
So that's the general idea. I'm pretty sure we can transform the OEP5 language into this new language I've described in the appendix, while retaining the backwards compatibility property.
But it will be a ton of work, and much prototyping to work out the details.
