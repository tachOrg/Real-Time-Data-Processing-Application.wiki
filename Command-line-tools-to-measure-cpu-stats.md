There are several tools you can use to measure cpu stats in Linux:

1. `top`: `top` command is used to display real-time information about the use of system resources such as CPU, memory and running processes.
- `b`: `-b` option, runs top in non-interactive mode, which means that the command is executed in the background without displaying real-time CPU and memory usage information on the screen. Instead, the information is written directly to the standard output (stdout) of the system.
- `n<number>`: `-n<number>` option, specifies that the top command is executed only once and then closed. By default, top runs continuously in interactive mode and updates real-time information on the screen. The -n option is used to specify the number of times the command should be executed.
- `load`: `load` option, contains the average system load is displayed at the top of the top output.
- `awk`: `awk` option, functions as a text processing tool, which allows you to process and manipulate the output of other commands in a flexible manner.