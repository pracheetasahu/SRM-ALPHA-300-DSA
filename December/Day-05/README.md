# Day 5 — Merge and Linked List Arithmetic

## Overview

Practised merging sorted linked lists and performing arithmetic on numbers represented as linked lists using manual pointer manipulation.

## Problems Completed

| No. | Problem | Time Complexity | Space Complexity |
|---|---|---|---|
| 1 | Merge Two Sorted Lists | O(n + m) | O(1) |
| 2 | Add Two Numbers | O(max(n, m)) | O(max(n, m)) |
| 3 | Add 1 to a Linked List Number | O(n) | O(1) |

## Approaches

1. Merge Two Sorted Lists: Compare nodes from both lists and attach the smaller node to the result using a dummy node. Edge case: one input list is empty.
2. Add Two Numbers: Add corresponding digits while maintaining a carry. Edge case: an additional carry remains after both lists end.
3. Add 1 to a Linked List Number: Reverse the list, propagate the carry, and reverse it back. Edge case: every digit is 9.

## Concepts Practised

- Merging sorted linked lists.
- Dummy node technique.
- Carry propagation.
- Reversing and reconnecting nodes.
- In-place pointer manipulation.

## Technology

Python — no library imports.

## Learning Outcome

Learned to merge linked lists and perform arithmetic directly on nodes without converting them into arrays.
