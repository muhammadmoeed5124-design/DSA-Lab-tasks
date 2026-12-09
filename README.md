# Data Structures and Algorithms (DSA) Labs

A collection of C++ programs written for my DSA course labs. Each program is self-contained, takes input from the console, and prints its result.

## Topics Covered

| # | Topic | Programs |
|---|-------|----------|
| 1 | Arrays and Strings | Sum, maximum, and layered display of 3D arrays; count vowels; reverse a string; palindrome checker |
| 2 | Bubble Sort | Ascending and descending order with algorithm and dry run |
| 3 | Insertion and Selection Sort | Descending order sorting; comparison and swap counts for 15 integers |
| 4 | Quick Sort and Searching | Quick Sort on student marks; Quick Sort with Interpolation Search |
| 5 | Linked Lists | Doubly Linked List (insert, delete, display); Circular Linked List (insert at rear, circular display) |
| 6 | Stack and Queue | Odd-digit stack; prime-digit queue; palindrome check using stack and queue |

## Project Structure

```
DSA-Labs/
├── Lab01-Arrays-Strings/
├── Lab02-Bubble-Sort/
├── Lab03-Insertion-Selection-Sort/
├── Lab04-Quick-Sort-Interpolation-Search/
├── Lab05-Linked-Lists/
├── Lab06-Stack-Queue/
└── README.md
```

## Requirements

- A C++ compiler such as g++ (C++11 or later)
- Any terminal, or an IDE such as Code::Blocks, Dev-C++, or VS Code

## How to Compile and Run

```bash
g++ filename.cpp -o program
./program
```

On Windows:

```bash
g++ filename.cpp -o program.exe
program.exe
```

## Concepts Practiced

- Multi-dimensional arrays and nested loops
- String manipulation without built-in helper functions
- Sorting algorithms: Bubble, Insertion, Selection, Quick
- Searching: Interpolation Search on sorted data
- Counting comparisons, swaps, and shifts to analyze performance
- Doubly and circular linked lists with dynamic memory
- Stack (LIFO) and queue (FIFO) using the STL with linked-list containers

## Complexity Summary

| Algorithm | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |
| Interpolation Search | O(1) | O(log log n) | O(n) | O(1) |

## Notes

- Programs that use a SAP ID work on any digits. Replace the sample digits or enter your own ID when prompted.
- Interpolation Search requires the array to be sorted first, so the program applies Quick Sort before searching.

## Author

**Muhammad Moeed**
Computer Systems Student | Embedded Systems and Digital Design
GitHub: [your-username](https://github.com/your-username)

## License

This repository is for educational purposes.
