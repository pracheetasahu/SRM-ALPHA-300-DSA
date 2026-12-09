# Day 9 — Doubly Linked List Operations

## Overview

Focused on reversing and traversing doubly linked lists in both directions. Practised deleting nodes using pointer-based operations.

## Problems Solved

1. Reverse a Doubly Linked List
2. Print DLL Forward and Backward
3. Delete Nth Node from End of DLL

## Implementation

| Problem | Technique | Time Complexity |
|---|---|---|
| Reverse DLL | Swap `prev` and `next` pointers | O(n) |
| Print Both Directions | Forward and backward traversal | O(n) |
| Delete Nth from End | Two-pointer technique | O(n) |

## Edge Cases Considered

- Empty and single-node lists
- Deleting the head node
- Deleting the last node
- N equal to the list length
- Invalid N values

## Key Learnings

- Traversing a DLL in both directions.
- Reversing a list without additional arrays.
- Updating both `prev` and `next` links during deletion.
- Maintaining correct head references.
