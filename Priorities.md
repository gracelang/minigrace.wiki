* Consolidate "branches" into gracelang/minigrace
* Setup Build Server 
  1. Building
  2. automated regression testing
* Better error messages
 1. give correct line numbers in correct modules
 2. turn off suggester
* File interaction on the web
 1. file IO operations that look like traditional text files  (Femi)
* Updating to use the new interface
* GUI support (replace GTK?)
   1.  Get entry and button to work in all browsers (or at least Firefox)
   2.  Provide support for keypresses in window (arrow keys are especially helpful)
   3.  Add components for labels, pop-up menus, sliders, and text areas
   4.  Get buttons so don't take up an entire box (entries are fine -- make like them)
   5.  Add better control for layout managers
   6.  support displaying images 
* Support "abstract"
  1. methods
  2. classes
* Optimize tail calls (making Animation more efficient)
* Respect annotations of confidential in top-level methods/objects in imported modules
* Someone should look at my Animation library to see if it can be simplified/improved
* Get dialect combining static type checking and objectdraw to work
* Introduce static typing into objectdraw
