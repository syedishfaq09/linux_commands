# Practical 09 — `fork()`, `exec()`, and `wait()` in C

## Objective
Demonstrate process creation, execution of another program, and parent-child synchronization.

## Program Concepts
- `fork()` — Create a child process.
- `getpid()` — Get the process ID.
- `execlp()` — Replace the child process image with the `ls -l` command.
- `wait()` — Have the parent wait for the child to complete.
- Error handling with `perror()`.

## Files
- `process.c` — C source code.
- `terminal-session.txt` — Compilation commands and sample output.

## Compile and Run
```bash
gcc process.c -o process
./process
```

## Learning Outcomes
Understand basic process creation and coordination in a Unix-like operating system.
