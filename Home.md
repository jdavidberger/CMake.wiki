### Pre-built binaries

[Available here](https://github.com/jdavidberger/CMake/releases). Make sure to grab ones specific to the debugger branch. 

### Build from source

The builder is built into the cmake binary, so you just build this branch as normal -- [see here](https://cmake.org/install/) for how to do that without cmake installed. 

### Instructions for using the CMake Debugger tool 

The CMake debug tool is enabled by adding the command line option '--debugger=<connection-type>', for example:

`cmake --debugger=stdin -G Xcode ..`

There are two current debugger-types supported: 

#### `--debugger=<port_num>`: Remote interface

The remote debugger interface starts a socket at the given port on localhost for external tools to communicate with. Commands and responses are represented in JSON. This mode is mostly meant for external tools to invoke CMake with, to allow them to externally control the debugger. 

See https://github.com/jdavidberger/CMakeDebugPlugin for a plug-in for any IntelliJ-based IDE (IntelliJ and CLion have been tested specifically) that communicates over this interface. See the README for the plugin for more info.

#### `--debugger=stdin`: Command line interface 

Currently supported commands:
    
* `bt` - Print backtrace
* `s[tep]` - Step over
* `q` - Quit
* `c` - Continue
* `print <var>` - Prints the value of the given variable. For instance, 'print CMAKE_GENERATOR'. 
* `br[eak] <file>:<line>` - Stops execution at the current file and line. You can also use the form 'br <line>' to put a breakpoint in the current file. Note that the file can be any substring in the file you want.
* `info br` - Prints all current breakpoints  
* `clear <breakpoint_id>` - Deletes the breakpoint at the given ID (from `info br`). If you omit the id, it deletes all breakpoints. 
* `b` - If entered while running, it will pause immediately. You do have to hit enter after the 'b' though.

Currently the command line option isn't fully featured; and serves more as a testbed for debug features. 