# Day 6 — Delete and Remove Linked List Nodes

## Overview

Practised removing duplicate nodes from sorted linked lists and deleting nodes based on a target value using pointer manipulation.

## Problems Completed

| No. | Problem | Time Complexity | Space Complexity |
|---|---|---|---|
| 1 | Remove Duplicates from Sorted List | O(n) | O(1) |
| 2 | Remove Duplicates from Sorted List II | O(n) | O(1) |
| 3 | Remove Linked List Elements | O(n) | O(1) |

## Approaches

1. Remove Duplicates from Sorted List: Compare adjacent nodes and skip repeated nodes. Edge case: an empty or single-node list.
2. Remove Duplicates from Sorted List II: Skip every occurrence of a repeated value using a dummy node. Edge case: all nodes contain the same value.
3. Remove Linked List Elements: Traverse the list and remove nodes matching the target value. Edge case: the head contains the target value.

## Concepts Practised

- Removing nodes through pointer updates.
- Detecting adjacent duplicates.
- Removing all occurrences of duplicate values.
- Dummy node technique.
- Handling head deletion.

## Technology

Python — no library imports.

## Learning Outcome

Learned different deletion techniques and understood how to safely update linked-list connections without converting the list into an array.
