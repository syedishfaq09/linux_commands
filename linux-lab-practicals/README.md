# Linux Lab Practicals — Section B

This repository contains the practicals for which programs/commands were provided in the supplied `Linux Basics.txt` file.

## Contents

1. Basic Linux file and directory commands
2. File permissions with `chmod`
3. Editing files with Vim and Nano
4. Shell script: variables, input, output and command-line arguments
5. Shell script: conditionals and loops
6. Shell script: file-checking utility
7. Menu-driven shell script using `case`
8. Process management commands
9. C program using `fork()`, `execlp()` and `wait()`
10. C program using `open()`, `read()`, `write()` and `close()`

> **Scope note:** The supplied text file contains material for the ten topics above. It does not provide programs or commands for the user/group-management, package-management/cron, or system-monitoring/networking practicals shown in the separate practical-list image, so those have not been added.

## Run on Ubuntu

Clone the repository:

```bash
git clone <your-repository-url>
cd linux-lab-practicals
```

Run a shell script:

```bash
chmod +x practical-04/variables_input_arguments.sh
./practical-04/variables_input_arguments.sh first second
```

Compile and run a C program:

```bash
gcc practical-09/process.c -o practical-09/process
./practical-09/process
```

```bash
gcc practical-10/file_system_calls.c -o practical-10/file_system_calls
./practical-10/file_system_calls
```

The `terminal-session.txt` files contain example terminal-style sessions for documentation. Output such as process IDs and directory listings can differ on your Ubuntu system.
