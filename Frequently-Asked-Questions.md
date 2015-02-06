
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

### Some parts of the model are not rendered correctly (e.g. holes)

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

For example:

`A - B*C - D*E`

becomes: `A-B-D + A-B-E + A-C-D + A-C-E`

..and if A is more complex:

`A+B - C*D - E*F`

becomes: `A-C-E + A-C-F + A-D-E + A-D-F + B-C-E + B-C-F + B-D-E + B-D-F`

All combinations have to be rendered, which can take some time, especially on older GPUs, and especially on low-end Intel GPUs.
