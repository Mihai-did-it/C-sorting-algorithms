# Sorting Algorithms Comparison

A comprehensive C implementation of four comparison-based sorting algorithms with performance analysis capabilities.

## Author
Mihai Lache

## Overview

This program implements and compares four different sorting algorithms:
- **Shell Sort** - An improved insertion sort using gap sequences
- **Batcher Sort** - A merge-based sorting network algorithm
- **Heap Sort** - A selection-based sort using a binary heap
- **Quick Sort** - A divide-and-conquer algorithm with partitioning

The program includes a performance analysis framework that tracks and reports the number of moves and comparisons performed by each algorithm, allowing for detailed performance comparison.

## Features

-  Four different sorting algorithm implementations
-  Performance statistics tracking (moves and comparisons)
-  Configurable random seed for reproducible testing
-  Variable array size testing
-  Configurable output display (partial or full array printing)
-  Support for running individual algorithms or all at once

## Building the Project

### Prerequisites
- C compiler (clang recommended)
- Make utility

### Compilation
```bash
make clean
make
```

This will compile all source files and create the `sorting` executable.

## Usage

```bash
./sorting [OPTIONS]
```

### Command Line Options

| Option | Description |
|--------|-------------|
| `-H` | Display help and usage information |
| `-a` | Enable all sorting algorithms |
| `-s` | Enable Shell Sort only |
| `-b` | Enable Batcher Sort only |
| `-h` | Enable Heap Sort only |
| `-q` | Enable Quick Sort only |
| `-n length` | Specify number of array elements (default: 100) |
| `-p elements` | Specify number of elements to print (default: 100) |
| `-r seed` | Specify random seed (default: 13371453) |

### Examples

Run all sorting algorithms with default settings:
```bash
./sorting -a
```

Run only Quick Sort with 1000 elements:
```bash
./sorting -q -n 1000
```

Run Shell Sort with custom seed and print first 50 elements:
```bash
./sorting -s -r 12345 -p 50
```

Compare all algorithms with 500 elements:
```bash
./sorting -a -n 500 -p 20
```

## Output Format

The program outputs performance statistics for each selected sorting algorithm:

```
Shell Sort, 100 elements, 1234 moves, 567 compares
    12345    67890    11111    22222    33333
    44444    55555    66666    77777    88888
    ...
```

Each line shows:
- **Algorithm name**
- **Number of elements** sorted
- **Total moves** performed
- **Total comparisons** performed

Followed by the sorted array elements (formatted in columns of 5).

## Project Structure

```
├── sorting.c          # Main program and command-line interface
├── batcher.c/.h       # Batcher sort implementation
├── shell.c/.h         # Shell sort implementation  
├── heap.c/.h          # Heap sort implementation
├── quick.c/.h         # Quick sort implementation
├── stats.c/.h         # Performance statistics tracking
├── set.c/.h           # Set operations for algorithm selection
├── gaps.h             # Gap sequences for Shell sort
├── Makefile           # Build configuration
└── README.md          # This file
```

## Algorithm Complexity

| Algorithm | Best Case | Average Case | Worst Case | Space Complexity |
|-----------|-----------|--------------|------------|------------------|
| Shell Sort | O(n log n) | O(n^1.25) | O(n^2) | O(1) |
| Batcher Sort | O(n log²n) | O(n log²n) | O(n log²n) | O(log²n) |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |

## Development

### Code Formatting
```bash
make format
```

### Cleaning Build Files
```bash
make clean
```

## Technical Notes

- Uses 32-bit unsigned integers for array elements
- Random number generation uses bitmasking (`random() & 0x3FFFFFFF`)
- Memory is dynamically allocated and properly freed
- Statistics are reset between different algorithm runs
- Compiler flags ensure strict error checking (`-Wall -Wextra -Werror -Wpedantic`)

---

*This project demonstrates the implementation and performance characteristics of fundamental comparison-based sorting algorithms in C.*
