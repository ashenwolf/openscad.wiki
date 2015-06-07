There are many existing frameworks that are helpful in identifying the goal. Some of them are described below.

## GLFW

* http://www.glfw.org/

* GLFW is an Open Source, multi-platform library for creating windows with OpenGL contexts and receiving    input and events.

* It is easy to integrate into existing applications and does not lay claim to the main loop.

* A possible reason that libraries like GLFW are needed is that OpenGL by itself does not provide any mechanisms for creating the necessary context, managing windows, user input, timing etc. There are several other libraries available for aiding OpenGL development. The most common ones are freeglut, an Open Source implementation of GLUT, and SDL. However, freeglut is mostly concerned with providing a stable clone of GLUT, while SDL is too large for some people and has never had OpenGL as its main focus. GLFW is predicated on the assumption that there is room for a lightweight, modern library for managing OpenGL contexts, windows and input.

* Although GLFW is written in C, bindings do exist to use the API with other programming languages including Ada, C#, Common Lisp, D, Go, Haskell, Java, Python, Rebol, Red, Ruby and Rust.

## GLC

* http://www.glc-lib.net/ (used in http://www.glc-player.net/)
* It is another high performance OpenGL library.

* GLC lib is a C++ library for high performance 3D application based on OpenGL and Qt4 or Qt5.

* GLC Lib is designed to render very complex 3D scene ( 100 000 parts, 40 000 000 triangles).

## LIBRETRO

* http://www.libretro.com/ (freenode: #retroarch)

* It is an API for Games/emulators etc.

* Libretro is an lightweight C/C++ API designed for emulators,games,media players,graphics applications,augmented reality.

* It specifies how to write a library, called Libretro core, so that it can be loaded by a frontend supporting Libretro API like RetroArch. 

* The frontend then manages video, audio and input. Libretro API can be used for example to strip emulator of it's GUI components and convert it into dynamic library called Libretro core. 

## CARTEL

* http://www.cs.ubc.ca/labs/imager/tr/2014/CartelModeling/Cartel_website/

* Cartel is a mesh visualization and modification tool designed for simplicity and clarity. It is built on top of a basic OpenGL 3.3 environment using the GLFW windowing system, and enables complex rendering effects through the easy use of shaders and textures. Deployment and compilation are simple due to the use of few, and common, dependancies. 

## SFML

* http://www.sfml-dev.org/

* Simple and Fast Multimedia Library (SFML) is a cross-platform software development library designed to provide a simple interface to various multimedia components in computers. It is written in C++ with bindings available for C, D, Java, Python, Ruby, .NET, Go, Rust, OCaml, Euphoria and Nim. Experimental mobile ports were made available for iOS and Android with the release of SFML 2.2.

* SFML handles window creation and input as well as the creation and management of OpenGL contexts. It also provides a graphics module for simple hardware-accelerated 2D graphics which includes text rendering utilizing FreeType, an audio module that utilizes OpenAL and a networking module for basic TCP and UDP communication.

* SFML is free and open-source software provided under the terms of the zlib/png license. It is available on Windows, Linux, OS X and FreeBSD.

## SDL

* http://www.libsdl.org/

* Simple DirectMedia Layer is a cross-platform development library designed to provide low level access to audio, keyboard, mouse, joystick, and graphics hardware via OpenGL and Direct3D. It is used by video playback software, emulators, and popular games including Valve's award winning catalog and many Humble Bundle games.

* SDL officially supports Windows, Mac OS X, Linux, iOS, and Android. Support for other platforms may be found in the source code. SDL is written in C, works natively with C++, and there are bindings available for several other languages, including C# and Python. SDL 2.0 is distributed under the zlib license. This license allows you to use SDL freely in any software.

## libQGLViewer

* http://www.libqglviewer.com/

## GamePlay

* http://gameplay3d.org/

## Horde3D

* http://www.horde3d.org/

## Magnum

* http://mosra.cz/blog/index-en.php (freenode: #magnum-engine)

## OpenSceneGraph

* http://openscenegraph.org/

## Qt3D 2.0 The FrameGraph

* http://www.kdab.com/qt3d-2-0-framegraph/
