# Day 17 — Convert Between Linked List Forms

## Overview
Practised converting linked lists between linear and circular structures and transforming a Binary Search Tree into a sorted circular doubly linked list using pointer manipulation.

## Problems Solved
1. Convert Singly Linked List to Circular
2. Convert Circular Linked List to Singly
3. Convert BST to Sorted Circular Doubly Linked List

## Approaches
- **Singly to Circular:** Connected the final node back to the head.
- **Circular to Singly:** Located the final node and changed its next pointer to `None`.
- **BST to Circular DLL:** Used inorder traversal to connect nodes in sorted order, then linked the first and last nodes.

## Concepts Practised
- Circular linked-list pointer manipulation.
- Singly and doubly linked-list conversions.
- Inorder BST traversal.
- Maintaining previous and next pointers.
- Reusing existing nodes.

## Learning Outcome
Understood how to change linked-list structures directly without using an intermediate array.
