# C++ Module 09 — STL Containers

Part of the 1337 / 42 Network C++ curriculum. This module applies the C++ Standard Template Library to data processing, expression evaluation and sorting.

## Exercises

| Directory | Project | Focus |
| --- | --- | --- |
| [ex00](ex00/) | Bitcoin Exchange | Processing dated exchange-rate records, validating input and looking up values in an ordered container. |
| [ex01](ex01/) | Reverse Polish Notation | Evaluating postfix arithmetic expressions with a stack. |
| [ex02](ex02/) | PmergeMe | Exploring merge-insertion sorting and comparing container-based implementations. |

Each exercise has a separate entry point, implementation, header and Makefile.

## Build

Requirements: a C++ compiler and `make`.

```bash
git clone https://github.com/abouabba/CPP_09.git
cd CPP_09
make -C ex00
make -C ex01
make -C ex02
```

Run each exercise from its own directory. Check its `main.cpp` for the expected arguments and its Makefile for the executable name. Bitcoin Exchange requires the appropriate exchange-rate input data.

## Concepts practiced

- STL containers, iterators and data lookup
- Input parsing, error handling and validation
- Stack-based expression evaluation
- Sorting algorithms and container performance
- Organizing independent C++ programs

## Author

[Abdessamad Bouabbadi](https://github.com/abouabba) — 1337 / 42 Network.
