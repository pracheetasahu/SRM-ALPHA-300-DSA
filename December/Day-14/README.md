# Day 14 — DLL Sorting and Flattening

## Overview

Focused on applying sorting algorithms to doubly linked lists and flattening multilevel linked structures while preserving node connections.

## Problems Solved

1. Sort a Doubly Linked List — Insertion Sort
2. Sort a Doubly Linked List — Merge Sort
3. Flatten a Multilevel Doubly Linked List

## Implementation

| Problem | Technique | Time Complexity |
|---|---|---|
| Insertion Sort | Direct node insertion | O(n²) |
| Merge Sort | Divide and conquer | O(n log n) |
| Flatten Multilevel DLL | Recursive traversal | O(n) |

## Edge Cases Considered

- Empty and single-node lists
- Already sorted lists
- Duplicate values
- Splitting and reconnecting DLL halves
- Nodes with multiple child levels
- Maintaining both `prev` and `next` pointers

## Key Learnings

- Implementing insertion sort without array conversion.
- Applying merge sort to doubly linked lists.
- Using recursion to flatten multilevel structures.
- Maintaining correct bidirectional links during complex operations.
