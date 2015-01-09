The manual has a (very short) explanation on how to use the command line:
https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Using_OpenSCAD_in_a_command_line_environment#Constants

A simple example for exporting multiple files using a batch-file/shell-script:
```
mode = 0;

module part1() {
     cube(20, center = true);
}

module part2() {
     cylinder(r = 5, h = 21, center = true);
}

module assembly() {
     difference() {
         part1();
         part2();
     }
}

if (mode == 1) {
     part1();
} else if (mode == 2) {
     part2();
} else {
     assembly();
}
```

Create a batch file (or shell script, or processing sketch, ...):
```
openscad -Dmode=0 -o all.stl params.scad
openscad -Dmode=1 -o part1.stl params.scad
openscad -Dmode=2 -o part2.stl params.scad 
```