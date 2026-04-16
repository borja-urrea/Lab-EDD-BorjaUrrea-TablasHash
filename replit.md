# HashMap Lab (C)

## Overview
This is a C language laboratory focused on implementing a HashMap (Hash Table) data structure using linear probing for collision resolution.

## Structure
- `hashmap.h` - Header file with struct definitions and function prototypes
- `hashmap.c` - Student implementation file (DO NOT MODIFY - student exercises)
- `main.c` - Word counter application using the HashMap
- `test.c` - Automated test suite
- `test.sh` - Shell script to compile, run tests, and optionally push to GitHub

## Building & Running
- **Run main app**: `gcc main.c hashmap.c -o main && ./main`
- **Run tests**: `bash test.sh`

## Workflow
- `Run HashMap` - Compiles and runs main.c (console output)

## Notes
- `hashmap.c` contains student exercises — the functions are stubbed out with instructions in Spanish
- The `enlarge_called` global variable is used by the test suite; do not remove it
