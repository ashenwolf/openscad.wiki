# Table of Contents

* [General](#general)
  * [How is OpenSCAD pronounced?](#how-is-openscad-pronounced)
* [Display](#display)
  * [What are those strange flickering artifacts in the preview?](#what-are-those-strange-flickering-artifacts-in-the-preview)
  * [Why are some parts (e.g. holes) of the model not rendered correctly?](#why-are-some-parts-eg-holes-of-the-model-not-rendered-correctly)
  * [Why is the preview so slow?](#why-is-the-preview-so-slow)
* [Import](#import)
  * [Why is my imported STL file only showing up with F5 but not F6?](#why-is-my-imported-stl-file-only-showing-up-with-f5-but-not-f6)
* [Language](#language)
  * [Why am I getting an error when writing a = a + 1?](#why-am-i-getting-an-error-when-writing-a--a--1)
* [User Interface](#user-interface)
  * [I'm not getting any menubar when running OpenSCAD in Ubuntu, how can I get it back?](#im-not-getting-any-menubar-when-running-openscad-in-ubuntu-how-can-i-get-it-back)
  * [Why are the error line numbers wrong?](#why-are-the-error-line-numbers-wrong)
* [Errors](#errors)
  * [Why am I getting "no top level geometry to render"?](#why-am-i-getting-no-top-level-geometry-to-render)

# Frequently Asked Questions

## General

### How is OpenSCAD pronounced?

The intended pronounciation is: __Open__ - __ESS__ - __CAD__

## Display

### What are those strange flickering artifacts in the preview?

[[images/OpenSCAD-z-fighting.png]]

This is typically caused by differencing objects that share one or more faces, e.g.:
```
difference() {
  cube(20, center = true);
  cylinder(r = 10, h = 20, center = true);
}
```

In most cases the final render will be fine, but it's recommended to make the cuts a little bit larger to prevent this type of issues.

See also: https://en.wikipedia.org/wiki/Z-fighting

### Why are some parts (e.g. holes) of the model not rendered correctly?

[[images/OpenSCAD-convexity.png]]

This can happen when using features like `linear_extrude()` or when importing objects. The complexity of the objects is not known. For more complex objects, the `convexity` parameter can be used to specify the value. Note that higher values will cause a slowdown in preview.

```
difference() {
    linear_extrude(height = 15) {
        difference() {
            square([50, 50]);
            translate([10, 10]) circle(5);
        }
    }
    translate([25, 25]) cube([5, 5, 40], center = true);
}
```

See also https://en.wikipedia.org/wiki/Convexity_%28mathematics%29

### Why is the preview so slow?

http://forum.openscad.org/Why-is-for-so-slow-tp11511p11531.html

This is hard to explain, but in essence, having intersections as the negative objects in difference is expensive. The preview rendering algorithm only allows having primitive objects as negatives, and everything else has to be unpacked.

For example (using `A+B` = `union()` / `A-B` = `difference()` / `A*B` = `intersection()`):

`A - B*C - D*E`

becomes: `A-B-D + A-B-E + A-C-D + A-C-E`

..and if A is more complex:

`A+B - C*D - E*F`

becomes: `A-C-E + A-C-F + A-D-E + A-D-F + B-C-E + B-C-F + B-D-E + B-D-F`

All combinations have to be rendered, which can take some time, especially on older GPUs, and especially on low-end Intel GPUs.

## Import

### Why is my imported STL file only showing up with F5 but not F6?

This is mostly caused by bad STL files, the best bet is to verify the STL file in a tool like Blender MeshLab or NetFabb and fix the issues. In essence the model needs to be manifold to be processed in OpenSCAD.

The reason for the model still showing up in preview mode is that there is no real geometry calculation going on yet. The preview simply draws the triangles from the STL.

There is one specific issue that causes problems called "Zero faces" (meaning the STL contains triangles with zero area because all 3 points are on one line) which are currently not handled well in OpenSCAD.
This can be fixed in MeshLab using `Filters -> Cleaning and Repairing -> Remove T-Vertices by Edge-Flip`. Set the Ratio to a very high value (e.g. 1000000), otherwise it's possible the model gets distorted.

See also http://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts/Modeling/PrintToolbox

## Language

### Why am I getting an error when writing a = a + 1?

http://forum.openscad.org/A-A-1-tp11385p11411.html

First of all, the question “why” we have these “limitations” will become more clear once we start better exploiting the opportunities.

* We need a “reduce” function to help collecting information depending on a list of input. Recursion is fine, but people tend to struggle with it and we could offer some help.
* We should probable disallow any attempt of reassignment, to make it more clear what’s going on. The only real reason we partially allow it is to allow cmd-line variable overrides.

To help think about things:
* Imagine every expression in OpenCAD being executed in parallel. Any dependency of existing expressions must be made explicit by hierarchical grouping. This will kill the idea of iterating in order to accumulate information.
* In terms of functions: Imagine a function expression being something you’d type into a spreadsheet cell. Not totally mappable, but it might help framing it.

Now, we _could_ add all kinds of sugar to help people apply their existing programming problem solving skills. Question is more if it really helps us, secondary who will spearhead the design of such language extensions, as we currently don’t really have attachment for these ideas on the dev team.

If you think about the OpenSCAD language as something similar to HTML, but for 3D modeling, you’d still have a need for various programs generating code in this language (similar to the plethora of HTML generators out there). There exist a number of tools for helping with OpenSCAD code generation from existing programming languages (python, ruby, C++, haskell, clojure off the top of my head) and there are tools offering Javascript interfaces for similar purposes (OpenJSCAD, CoffeeSCAD). Until we have a really good reason to do so in OpenSCAD proper, and a really good candidate for which language to support, I think it’s better to keep these things separate. 

## User Interface

### I'm not getting any menubar when running OpenSCAD in Ubuntu, how can I get it back?

This seems to be caused by Ubuntu messing with Qt to move the menubar somewhere else (e.g. top of the screen).

That problem hits other applications too, see https://bugs.launchpad.net/ubuntu/+source/appmenu-qt5/+bug/1307619

There are two things that could help:

* Set the `QT_QPA_PLATFORMTHEME` environment variable to an empty string (the default is probably appmenu-qt5) or simply run OpenSCAD with `QT_QPA_PLATFORMTHEME= openscad`
* Remove the appmenu-qt5 package to globally disable menubar changes for all applications

### Why are the error line numbers wrong?

That is a limitation/bug in the current parser that handles `include<>` basically as copy&paste of content. In some cases it's possible to work around the issue by placing the `include<>` statements at the end of the file.

When depending on libraries, it's recommended to use `use<>` instead which does not have that problem and also automatically inhibits any top-level geometry of that file (which might be there as demo for the library).

## Errors

### Why am I getting "no top level geometry to render"?

This can have different reasons, some common ones include

**Missing / Commented out module call**

```
module model() {
  cube(20);
}
%model();
```
Using the `%` modifier does not only make the part transparent, it's not included in the final render!

**Difference / Intersection with wrong translated objects**

The easiest way to solve this type of issues is to highlight the objects using the `#` modifier and see if the objects are placed at the position where they should be.

**Importing broken STL files**

See [Why is my imported STL file only showing up with F5 but not F6?](#why-is-my-imported-stl-file-only-showing-up-with-f5-but-not-f6))
