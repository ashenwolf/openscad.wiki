OpenSCAD.Net
============

This project is an attempt to create a .Net assembly that can be used from the managed applications to perform rendering of CSG (Constructive Solid Geometry) models and generate the solid STL models using the OpenSCAD input.

Plan of attack
--------------

- [ ] Attempt to build original OpenSCAD software using the VS2012 compiler
- [ ] Strip the UI of OpenSCAD and move render and script file parsing into the separate DLL
- [ ] Wrap the interfaces into managed code, make the assembly able to be embedded into managed app 
- [ ] Wrap the render with ANGLE to allow embedding into DirectX context (i.e. to be used seamlessly with WPF-based applications).
