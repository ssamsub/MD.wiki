# Welcome to the MD wiki!

This is a simple tool I developed for internal use at one of my previous employers.
The idea is to automate the process of examining the local variables at given breakpoints in two versions of a C++ application.

## Approach
Spawn GDB debugger in the background and the C++ application we want to debug/examine.
Create two pipes to read from and write into GDB.
User is asked to enter the pid (process ID) of the C++ application to attach to, and a list of breakpoints.
Once these details are entered, this tool will ask GDB to attach to the C++ application and run until breakpoints are hit. For each breakpoint hit, it will dump the local variables and their values.

Users/developers can use these dumps to examine differences between different versions of the application and identify runtime differences and narrow down issues arising between releases of the application.
