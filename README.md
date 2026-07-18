# Computation 1

C programming coursework for the Computation 1 course at TU Eindhoven (Electrical
Engineering). The repository collects the weekly assignments, extra practice, and past
exam solutions written while learning C from the ground up: control flow, arrays and
strings, pointers, dynamic memory, structs, and a short detour into RISC-V assembly.

Each week has one graded assignment at its top level and an `other/` folder with the
smaller practice programs used to get there. The programs are console applications that
read commands or data from standard input and print results, which is the format the
course used for automated grading.

## What each week covers

- **week1, complex calculator.** A command-driven calculator for complex numbers that
  keeps a running value and applies operations (add, subtract, multiply, conjugate,
  reciprocal, print) entered as single-character commands.
- **week2, arrays and strings.** Character array manipulation from scratch: counting
  occurrences, inserting and replacing characters at a position, and slicing, with a
  helper that prints arrays including the `\0` and `\n` bytes so the memory layout is
  visible.
- **week3, matrix operations.** A small MATLAB-style matrix tool over fixed-size
  two-dimensional arrays, with dimension-checked addition and multiplication and
  formatted printing.
- **week4, sorting and pointers.** Storing multiple names in a single character buffer
  addressed through an array of pointers, then sorting them by manipulating the pointers
  rather than copying the strings.
- **week5, dynamic memory.** A `struct person` list built with `malloc`, `free`, and
  `strcpy`, including sorting and range printing. Written to run under the course
  `minigrind` allocation checker.
- **week6, navigation.** Grid pathfinding: a maze of walls, start, and destination cells
  is read into a dynamically allocated grid and searched for a route. The `other/` folder
  also holds a RISC-V assembly greatest-common-divisor routine (`common-divisor.s`).
- **week7, concordance.** Reads text and builds a concordance: a table of unique words,
  each with the list of positions where it appears, using dynamically allocated word
  storage.
- **week8, practice exam.** A fixed-capacity dictionary of dynamically allocated words
  with add, lookup, and count operations, written as timed-exam practice.

## Repository structure

```
week1 .. week8/   weekly assignment (top level) plus an other/ practice folder
exams/            past exam solutions (2022) and pointer/strcmp study programs
.vscode/          gcc build task
```

## Building and running

The programs are single-file C99 console applications. Compile one with gcc and run it,
feeding input on standard input:

```
gcc -g week3/matlab.c -o matrix
./matrix
```

The included `.vscode/tasks.json` builds the active file with MinGW-w64 gcc on Windows,
which is the setup used during the course.

## Technologies

C (C99), gcc / MinGW-w64, and a small amount of RISC-V assembly.
