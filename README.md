# ⬡ PassForge — Automatic Password Generator
### DSA Project | KL University · CSE-1 · 25SC1204E · PBL Status 3

---

## 📁 Project Structure (VS Code)

```
PassForge/
│
├── index.html              ← Main entry point (open this in browser)
│
├── css/
│   ├── style.css           ← Global variables, layout, header, hero, footer
│   └── components.css      ← Cards, buttons, inputs, tables, console, visualizers
│
├── dsa/                    ← 🔴 Pure DSA logic — NO UI code here
│   ├── Array.js            ← DynamicArray, PasswordEntry, PasswordAnalyzer
│   ├── Stack.js            ← Stack (array + linked), InfixToPostfix, BalancedSymbols
│   ├── Queue.js            ← SimpleQueue, CircularQueue, PriorityQueue, Deque, LinkedQueue
│   ├── LinkedList.js       ← SinglyLL, DoublyLL, CircularLL, Floyd's CycleDetector
│   ├── HashTable.js        ← ChainingHashTable, OpenAddressingHashTable, HashFunctions
│   ├── Searching.js        ← LinearSearch, BinarySearch (iterative+recursive), Benchmark
│   └── Sorting.js          ← BubbleSort, SelectionSort, InsertionSort, MergeSort, QuickSort, HeapSort
│
├── js/                     ← 🟢 UI rendering — uses dsa/ classes
│   ├── utils.js            ← $(), clog(), sleep(), PasswordGenerator, AppState
│   ├── generator.js        ← GeneratorUI module
│   ├── vault.js            ← VaultUI module
│   ├── searchUI.js         ← SearchUI module
│   ├── sortUI.js           ← SortUI module
│   ├── stackUI.js          ← StackUI module
│   ├── queueUI.js          ← QueueUI module
│   ├── linkedlistUI.js     ← LinkedListUI module
│   ├── hashingUI.js        ← HashingUI module
│   ├── javacode.js         ← JavaCodeUI module (reference page)
│   └── app.js              ← Bootstrap — navigation, home cards, particles, init
│
└── java/
    └── DSA_Complete.java   ← ☕ Complete Java source: all 8 DSA concepts in one file
```

---

## 🚀 How to Run

### Option 1 — Direct (simplest)
1. Open `PassForge/` folder in **VS Code**
2. Right-click `index.html` → **Open with Live Server**
3. Or just double-click `index.html` in File Explorer

### Option 2 — VS Code Live Server
1. Install extension: **Live Server** by Ritwick Dey
2. Open `index.html` → click **Go Live** in status bar

### Option 3 — Python HTTP server
```bash
cd PassForge
python -m http.server 5500
# Open: http://localhost:5500
```

---

## ☕ Java Code — How to Run

```bash
cd PassForge/java
# Compile (each class separately or together):
javac DSA_Complete.java
java Main
```

Expected output:
```
=== PassForge DSA Demo ===
[GEN] xK#p2!mQ...  strength=95
[STACK] Top: ...
[QUEUE] Processing: ...
[SORT] Strongest: ...
[LL] Cycle: false
[HASH] Search ...
[LINEAR] Index of 67: 3
[BINARY] Index of 89: 5
[STACK] Postfix of A+B*(C-D)/E: ABCD-*E/+
[STACK] Balanced [(A+B)]: true
=== All DSA Modules Complete ===
```

---

## 📚 DSA Concepts Covered

| File | Concept | CO | Complexity |
|------|---------|-----|-----------|
| `dsa/Array.js` | Dynamic Array, ArrayList | CO2 | O(1) access, O(n) delete |
| `dsa/Stack.js` | Stack (LIFO), Infix→Postfix, Balance check | CO3 | O(1) push/pop |
| `dsa/Queue.js` | Simple/Circular/Priority Queue, Deque | CO3 | O(1) enqueue/dequeue |
| `dsa/LinkedList.js` | Singly/Doubly/Circular LL, Floyd's | CO2 | O(1) head, O(n) tail |
| `dsa/HashTable.js` | Chaining, Linear/Quad/Double Hashing | CO4 | O(1) avg |
| `dsa/Searching.js` | Linear Search, Binary Search | CO1 | O(n), O(log n) |
| `dsa/Sorting.js` | Bubble/Selection/Insertion/Merge/Quick/Heap | CO1 | O(n²), O(n log n) |

---

## 🎯 PBL Status 3 Checklist

- ✅ **Status 1** — UI using HTML + CSS (`css/style.css`, `css/components.css`)
- ✅ **Status 2** — Functional JavaScript (`js/` folder, all UI modules)
- ✅ **Status 3** — DSA concepts in subfolder (`dsa/` folder), console output on every operation
- ✅ **Java source** — `java/DSA_Complete.java`
- ✅ **CO1** — Searching + all Sorting algorithms
- ✅ **CO2** — Array, Singly/Doubly/Circular Linked List
- ✅ **CO3** — Stack, Queue, Circular Queue, Priority Queue, Deque
- ✅ **CO4** — Hash Table (chaining + open addressing)
- ✅ **CO5** — Practical applications (password vault, batch scheduler, history)
- ✅ **CO6** — Full project demonstrating all DSA in one application

---

*KL University · Department of CSE-1 · Course 25SC1204E · Data Structures and Algorithms - I · 2025–2026 Even Sem*
