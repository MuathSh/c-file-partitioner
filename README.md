# C File Partitioner

A command-line utility in C for splitting binary files into numbered chunks using ceiling block-size calculation.

## Overview
This project reads a binary file (up to 1 MB) and divides it into 4 to 16 parts (`<filename>.1`, `<filename>.2`, ...) while preserving all bytes across blocks. Built as a systems programming exercise to practice binary file I/O, `fstat`, dynamic buffer allocation, and input validation in C.
