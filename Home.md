Welcome to the OpenSCAD wiki!

Below is the original OpenSCAD wiki. [[Read here|openscad-net-home]] for more info on the OpenSCAD.Net project.

# Overview

* [FAQ - Frequently Asked Questions](Frequently Asked Questions)
* [[Google Summer of Code 2015]]
* [[Development HOWTO]]
* [[Ideas for Development Tasks]]
* [[OpenSCAD Enhancement Proposals]]

# New Language Features

## Basic language features

### [[File Format Versioning]]

### [[OEP1:-Generalized-extrusion-module]]

### [[List and Array operations]]

### [[Multi-material support]]

## Geometry features
### Line and point geometries

# New functionality

## SVG import
Today we support DXF importfor 2D data. SVG is a much more widely used format for this.Importing needs to be robust and well tested.

Difficulty: Pretty straight-forward. The interface would be providing line segments to an internal 2D polygon class

## OBJ import/export

For import, see https://github.com/openscad/openscad/issues/351

# New GUI Features

## [[GUI Feedback Loop Helpers]]

## [[Remember Export Path]]

# Infrastructure/Refactoring/Optimization opportunities

## No implicit union

See https://github.com/openscad/openscad/issues/350