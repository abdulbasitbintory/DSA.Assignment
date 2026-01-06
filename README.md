# DSA Assignment (Java, From Scratch)

DSA class assignment implemented in **Java** with **no built-in collections** (no `ArrayList`, `LinkedList`, etc.). Each question is placed in a **separate class**, and **all required functions are called from `Main.java`**. Time complexities are included where asked, and the code focuses on the easiest, most readable implementations.
## File Structure

```txt
src/
├─ Main.java
├─ Q1_DoublyLinkedList.java
├─ Q2_ArrayQueue.java
├─ Q2_LinkedListQueue.java
├─ Q3_Searching.java
├─ Q4_RecursionProblems.java
├─ Q5_Sorting.java
└─ Q6_BST.java
```

## Q1: Doubly Linked List (DLL)
This part implements a **Doubly Linked List** from scratch using nodes that store `data`, `next`, and `prev`. The goal is to support both-direction traversal and correctly maintain `head` and `tail` pointers during insertions and deletions. The program demonstrates inserting at the beginning/end, printing forward/backward, deleting first/last nodes, deleting by value, deleting before/after a given value, and scanning the list to find minimum and maximum values while handling edge cases like empty list and missing values.

**Time Complexity (DLL)**
- `insertFirst`, `insertLast`: **O(1)**
- `deleteFirst`, `deleteLast`: **O(1)**
- `deleteByValue`, `deleteBeforeValue`, `deleteAfterValue`: **O(n)**
- `findMin`, `findMax`: **O(n)**

## Q2: Queue Implementation
This question implements the queue ADT in two ways to highlight tradeoffs: an **array-based queue with dynamic resizing** and a **linked-list-based queue**. The array queue uses a circular buffer (`head`, `tail`, `size`) and doubles its capacity when full, showing the resize step during execution. The linked list queue maintains `head` and `tail` nodes to keep both enqueue and dequeue operations constant time. Both versions also compute minimum and maximum values by scanning the current elements.

**Comparison**
- **Array Queue**
  - Enqueue: **O(1) amortized** (resize is **O(n)** occasionally)
  - Dequeue/Peek: **O(1)**
  - Memory: contiguous array; may over-allocate after resizing
- **Linked List Queue**
  - Enqueue/Dequeue/Peek: **O(1)**
  - Memory: extra pointer overhead per node; no resizing required
- Min/Max (as implemented by scanning): **O(n)** for both

## Q3: Searching Algorithms
This section implements searching on a **sorted array** and demonstrates both iterative and recursive approaches. It includes **iterative binary search** (to find 20), **recursive binary search** (to find 25), and **recursive linear search** (to find 12). It also finds minimum and maximum values using recursion. Binary search requires sorted data because it relies on the array’s ordering to decide which half can be discarded after checking the middle element.

**Complexities**
- Binary Search: **O(log n)** time  
  - Iterative space: **O(1)**  
  - Recursive space: **O(log n)** (call stack)
- Recursive Linear Search: **O(n)** time, **O(n)** space
- Min/Max using recursion: **O(n)** time, **O(n)** space

## Q4: Recursion Problems
This part solves common problems using **recursion only**, emphasizing clear **base cases** and **recursive cases**. It includes factorial, Fibonacci, sum of array elements, checking if an array is sorted, and finding min/max in an array. Each method reduces the problem size at every call (usually by moving an index forward) until it reaches a base condition, then returns results back up the call stack.

## Q5: Sorting Algorithms
This section implements **Merge Sort** and **Quick Sort** for the array `{5, 1, 4, 2, 8}`. Merge sort follows divide-and-conquer with an auxiliary array for merging sorted halves, guaranteeing **O(n log n)** even in the worst case. Quick sort partitions the array around a pivot and recursively sorts subranges; it is usually fast in practice but can degrade to **O(n²)** in the worst case depending on pivot choice and input order.

**Merge Sort vs Quick Sort**
- Merge Sort: Time **O(n log n)** (best/avg/worst), Space **O(n)**
- Quick Sort: Time **O(n log n)** avg/best, **O(n²)** worst, Space **O(log n)** avg (recursion)

## Q6: Binary Search Tree (BST)
This part builds a **Binary Search Tree** by inserting values `50, 30, 70, 20, 40, 60, 80` and then performs classic BST operations. It prints inorder/preorder/postorder traversals, searches for 60, deletes node 80 (handling standard BST delete cases), finds minimum and maximum values, counts total and leaf nodes, and computes tree height. BST performance depends on balance: operations are efficient on average but can degrade if the tree becomes skewed.

**BST Complexity (typical)**
- Insert/Search/Delete: **O(log n)** average, **O(n)** worst-case
- Traversals/Counts/Height: **O(n)**

