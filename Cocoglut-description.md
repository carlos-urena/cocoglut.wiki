# COCOGLUT
**A basic implementation of GLUT over COCOA:**

This project is aimed at obtaining a basic implementation of GLUT API for OSX, where 'basic' means to provide the ability for creating/destroying windows and for handling redraw, keyboard, mouse, idle and timer events. This implementation uses the COCOA framework, so you can take advantage of full retina display resolution. Current version seems to work correctly, at least for the test program in the repository.

The current (Dic-15) solution provided by Apple is an implementation for GLUT which runs over XQuartz, thus halving retina display resolution. Building the library does not requires any XCode IDE project files, it can be built and linked from the command line. It neither uses any nib file.

Any help is appreciated. Actually, I miss implementations for the menu and font related functions in GLUT, but I have not a lot of time for this. 
