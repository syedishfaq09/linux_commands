# Practical 10 — Linux File System Calls in C

## Objective
Demonstrate low-level file operations using Linux system calls.

## System Calls Covered
- `open()` — Open or create a file.
- `write()` — Write data to a file or standard output.
- `read()` — Read data from a file.
- `close()` — Close a file descriptor.

The program creates `sample.txt`, writes a message, reopens it, reads its contents, and displays them.

## Files
- `file_system_calls.c` — C source code.
- `terminal-session.txt` — Compilation commands and sample output.

## Compile and Run
```bash
gcc file_system_calls.c -o file_system_calls
./file_system_calls
```

## Learning Outcomes
Understand file descriptors and basic low-level file input/output in Linux.
