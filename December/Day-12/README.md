# Day 12 — LRU Cache Design

## Overview

Implemented an LRU Cache using a custom doubly linked list and dictionary. Practised constant-time node movement and deletion using direct pointer manipulation.

## Problems Completed

1. Design LRU Cache
2. Move a Node to Front of DLL
3. Delete Last Node of DLL

## Approaches

- **LRU Cache:** Combined a dictionary for O(1) lookup with a doubly linked list to maintain usage order.
- **Move Node to Front:** Detached a node and reinserted it at the head.
- **Delete Last Node:** Used the tail pointer to remove the final node directly.

## Concepts Practised

- LRU Cache implementation
- Hash map and DLL combination
- Most Recently Used and Least Recently Used ordering
- Pointer re-wiring
- O(1) insertion, deletion and lookup

## Learning Outcome

Understood how a hash map and doubly linked list work together to implement an efficient LRU Cache without using OrderedDict.
