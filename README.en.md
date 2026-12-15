# Algorithms and data structures

[Português](README.md) · **English**

Study implementations of algorithms and data structures in C, Java and TypeScript.

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

> **Status:** three C files use functions before declaring them. The two `Tree234.c` files only compile on GCC 14 or later with the `-fpermissive` option, and `trees/full_strict_binary_tree.c` does not compile yet.

## Contents

| Folder | What it has |
|---|---|
| `linked-list/` | Singly, doubly, circular and doubly circular lists |
| `stack/` | Stack with an array and with a linked list |
| `queue/` | Queue and deque, circular and linked-list based |
| `hash/` | Hash tables in C and Java |
| `trees/` | Binary, search, AVL, B+, Patricia and Trie trees |
| `trees/self-balancing/` | AVL, red-black and 2-3-4 trees, in complete and simplified versions |
| `sorting/` | Bubble, heap, insertion, merge, quick and selection sort |
| `searching/` | Linear and binary search |
| `data-compression/` | RLE, Shannon-Fano, Huffman, LZ77, LZ78 and LZW |

The difference between the complete and simplified versions is explained in [`trees/self-balancing/readme.md`](trees/self-balancing/readme.md).

## Getting started

```bash
git clone https://github.com/maria-brito15/algorithms-and-data-structures.git
cd algorithms-and-data-structures
```

Each C file is independent and has its own `main` function:

```bash
gcc -o quick_sort sorting/quick_sort.c
./quick_sort
```

---

Developed by [Maria Brito](https://mariabdev.netlify.app/)
