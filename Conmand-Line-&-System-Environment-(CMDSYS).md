PLASMA, as implemented on the Apple 8 bit machines, runs from a command line environment that provides basic filesystem navigation as well as the ability to launch system programs and PLASMA programs. This environment allows automatic dependency loading for modules, a default directory for system libraries and programs, and a number of utilities to operate on the filesystem all within the command line interface without resorting to system programs. The PLASMA editor and compiler can be run from the command line.

# Built-in commands
| Command | Operation |
|---------|-----------|
| C [prefix] | Catalog |
| P <prefix> | set Prefix |
|    \\   | move up a directory |
| -\<system app\> | launch system application |
| +\<PLASMA app\> | launch PLASMA application |

Many applications can take command line arguments. Simply type them after the program separated by a space.