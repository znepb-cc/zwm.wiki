## Object Types
### table `windowSettings`
 A table that defines settings for a window. Below is all variables that can be included in a `windowSettings` table. All variables listed below have defaults.
 - `title` Defines the title of a window. If no title is supplied, the
   title will be set to the file name of the path. If a window is
   created with a `function` and not a `string`, the title will be
   labeled as `Untitled`. `
- `showTitlebar` Defines whether or not to show
   the title bar on the window. The default for this value is `true`.
 - `width` Defines the width of the window. The default value is 20.
 - `height` Defines the height of a window. The default value is 10.
 - `x` The X position on the screen where the window will be placed. This will default to the center of the screen on the X axis.
 - `y` The Y position on the screen where the window will be placed. The default is the same as the X axis, except on the Y axis.

### string `path`
A string that is a path to a file. Self-explanatory, basically.

### table `process`
Contains all variables in `windowSettings` with an added `path`, `minimized`, `coroutine`, `window`, and `maximized` tag.

### table `processes`
A list of processes.

## Functions
### int  `wm.createWindow(path path, windowSettings windowSettings)`
Creates a window with the specified `path` and `windowSettings`.  Returns the ID of the created process.
### nil `wm.selectProcess(int pid)`
Selects a process with the specified `pid`.  This does not unminimize a process.
### nil `wm.unminimizeProcess(int pid)`
Unminimizes a process.  This does not bring a process to the front.
### int, int `wm.getSize()`
Returns the size of the screen the window manager is running on.
### processes `wm.listProcesses()`
Returns a table containing all running processes.
### process`wm.getSelectedProcess()`
Gets the currently selected process.
### int `wm.getSelectedProcessID()`
Gets the process ID of the currently selected process.
### nil `wm.endProcess(int pid)`
Ends a process with the specified `pid`.
### nil `wm.changeSettings(int pid, windowSettings newWindowSettings)`
Changes the current window settings to the specified `newWindowSettings`.