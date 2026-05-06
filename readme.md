<div align="center">

# 📊 Data Structures Assignment 4
**Python implementations of core data structures and algorithms.**

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://python.org)
[![Assignment](https://img.shields.io/badge/Assignment-DS_Assign_4-brightgreen.svg)]()
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()

</div>

---

## 👨‍🎓 Student Profile

| Attribute | Details |
| :--- | :--- |
| **Name** | Harsh Dev Jha |
| **Roll No.** | 2501010168 |
| **Course** | Btech CSE Core |
| **Section** | A |

---

## 📑 Table of Contents
- [Implemented Data Structures](#-implemented-data-structures)
- [Project Structure](#-project-structure)
- [Execution & Outputs](#-execution--outputs)
- [Technical Insights](#-technical-insights)

---

## 🚀 Implemented Data Structures

### 1️⃣ Binary Search Tree (BST)
> A node-based binary tree data structure where each node has at most two child nodes, with left children containing values less than the parent and right children containing values greater than the parent.
- **Operations Supported:** `insert`, `search`, `delete`, and `inorder` traversal.
- **Location:** `BST/bst.py`

### 2️⃣ Graph (Adjacency List)
> A directed, weighted graph data structure implementation optimized for sparse graph operations.
- **Features:** Breadth-First Search (BFS) and Depth-First Search (DFS) traversals.
- **Location:** `Graph/graph.py`

### 3️⃣ Standalone Traversals
> Dedicated script demonstrating purely the logic for BFS and DFS graph search algorithms.
- **Location:** `BFS_DFS/traversals.py`

### 4️⃣ Hash Table
> A robust dictionary-like structure using a custom hashing algorithm.
- **Operations Supported:** `insert`, `retrieve`, `delete`.
- **Collision Strategy:** Separate Chaining (resolves collisions by storing lists of key-value pairs at each hash index).
- **Location:** `HashTable/hash_table.py`

---

## 📂 Project Structure

```text
DS_Assign_4/
├── BFS_DFS/
│   └── traversals.py
├── BST/
│   └── bst.py
├── Graph/
│   └── graph.py
└── HashTable/
    └── hash_table.py
```

---

## 💻 Execution & Outputs

To test any of the data structures, run the respective Python script from the root directory. Below are the execution commands and their expected outputs.

<details>
<summary><b>1. Binary Search Tree (BST)</b> <i>(Click to expand)</i></summary>

```bash
python BST/bst.py
```
**Expected Output:**
```text
BST inorder: [20, 30, 40, 50, 60, 70, 80]
After delete 20 inorder: [30, 40, 50, 60, 70, 80]
Search 60 exists: True
```
</details>

<details>
<summary><b>2. Graph (BFS/DFS)</b> <i>(Click to expand)</i></summary>

```bash
python Graph/graph.py
```
**Expected Output:**
```text
Graph BFS from A: ['A', 'B', 'C', 'D', 'E']
Graph DFS from A: ['A', 'B', 'D', 'E', 'C']
```
</details>

<details>
<summary><b>3. Traversals (Standalone Demo)</b> <i>(Click to expand)</i></summary>

```bash
python BFS_DFS/traversals.py
```
**Expected Output:**
```text
BFS: ['A', 'B', 'C', 'D']
DFS: ['A', 'B', 'D', 'C']
```
</details>

<details>
<summary><b>4. Hash Table</b> <i>(Click to expand)</i></summary>

```bash
python HashTable/hash_table.py
```
**Expected Output:**
```text
Get 6: six
Delete 1: True
Get 1: None
0: []
1: [[6, 'six'], [11, 'eleven']]
2: []
3: []
4: []
```
</details>

---

## 📝 Technical Insights

* **Space Complexity of Graph:** By utilizing an **adjacency list**, the space complexity is kept at `O(V + E)` (Vertices + Edges), making it highly efficient compared to adjacency matrices (`O(V^2)`), especially for sparse graphs.
* **Traversal Mechanics:** 
  * **BFS** leverages a **Queue** (FIFO) to explore nodes level-by-level.
  * **DFS** uses a **Stack** (LIFO, via recursion) to explore as deep as possible before backtracking.
* **Hash Collision Handling:** Separate chaining prevents data loss during hash collisions. If two keys hash to the same bucket index `k`, they are both appended to a linked structure (a Python list here) at index `k`. This ensures deterministic retrieval at `O(1)` average time complexity.
