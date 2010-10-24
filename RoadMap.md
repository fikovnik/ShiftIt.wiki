This page describe the road map for future release. Items in *italic* have been already coded.

## ShiftIt 1.5
* *Integrate refactoring branch that contains following changes*
  * Overall code improvement
  * Fixing positioning on multiple displays
  * Adding X11 windows support
  * Ability to reveal menu when it has been disabled
  * Check for only one instance
  * Disable hot keys
* Ability to restore window to its original size/position

## ShiftIt 1.6
* Add customizable actions
  * Using simple expression to define new action that will change window size and position and ability to bind it to a hot key

## ShiftIt 2.0
This version should move ShiftIt application to become a fully customizable OSX tiling window organizer. So all window related operations like positioning, sizing, focusing and moving over different workspaces should be possible to do using keyboard.

There should be a separation from the application itself and a ShiftIt framework that provides API for getting information about current windows on all screens and functions to modify their properties (position, size, focus). 

It should also provide for defining a placeholders for application so when an application is started it will be positioned to a specified location.
