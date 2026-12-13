# Day 13 — Advanced Doubly Linked List Operations

## Overview

Practised advanced doubly linked list operations involving rotation, random pointer cloning, and reversing nodes in groups.

## Problems Completed

1. Rotate a Doubly Linked List
2. Clone Doubly Linked List with Random Pointer
3. Reverse DLL in Groups of K

## Approaches

- **Rotate DLL:** Connected the tail to the head temporarily and broke the circular connection at the new tail.
- **Clone DLL:** Used a dictionary to map original nodes to cloned nodes and reconnect all pointers.
- **Reverse in Groups:** Reversed both pointers within each group and reconnected neighbouring groups.

## Concepts Practised

- DLL rotation
- Random pointer handling
- Hash map for node mapping
- Group-based pointer reversal
- Bidirectional pointer connections

## Learning Outcome

Improved understanding of complex DLL operations through direct pointer manipulation without converting the list into arrays or using stacks.
