# Day 10 — DLL Position Operations

## Overview

Implemented position-based insertion and deletion in doubly linked lists. Also explored deleting a node when only its pointer is provided.

## Problems Solved

1. Insert at Position in DLL
2. Delete at Position in DLL
3. Delete Node Given Only Its Pointer

## Implementation

| Problem | Technique | Time Complexity |
|---|---|---|
| Insert at Position | Traverse and reconnect pointers | O(n) |
| Delete at Position | Locate and unlink the node | O(n) |
| Delete Given Pointer | Direct neighbour reconnection | O(1) |

## Edge Cases Considered

- Inserting at the head
- Deleting the head or only node
- Invalid positions
- Updating both `prev` and `next`
- Handling the tail limitation in pointer-only deletion

## Key Learnings

- Maintaining both directions of a DLL.
- Rewiring neighbouring nodes during insertion and deletion.
- Understanding when an operation can be performed in O(1) time.
