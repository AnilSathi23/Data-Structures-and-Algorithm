# Data Structures & Algorithms in Java — Study Guide

Interview-prep reference built from the four course lessons. All code is Java, compiled and run; outputs are real.

## Contents

- [Part 1: Foundations](#part-1-foundations)
  - [1.1 Data structures and data types](#11-data-structures-and-data-types)
  - [1.2 Why data structures matter](#12-why-data-structures-matter)
  - [1.3 Primitive and non-primitive types](#13-primitive-and-non-primitive-types)
  - [1.4 Linear and non-linear data structures](#14-linear-and-non-linear-data-structures)
  - [1.5 What is an algorithm?](#15-what-is-an-algorithm)
  - [1.6 Time complexity and Big-O](#16-time-complexity-and-big-o)
  - [1.7 Space complexity](#17-space-complexity)
- [Part 2: Linear Data Structures](#part-2-linear-data-structures)
  - [2.1 Arrays](#21-arrays)
  - [2.2 Dynamic arrays (how ArrayList works)](#22-dynamic-arrays-how-arraylist-works)
  - [2.3 Two-dimensional arrays](#23-two-dimensional-arrays)
  - [2.4 Matrix operations](#24-matrix-operations)
  - [2.5 Linked lists](#25-linked-lists)
  - [2.6 Stacks](#26-stacks)
  - [2.7 Queues](#27-queues)
  - [2.8 Java's built-in stacks, queues and deques](#28-javas-built-in-stacks-queues-and-deques)
- [Part 3: Non-Linear Data Structures](#part-3-non-linear-data-structures)
  - [3.1 Trees](#31-trees)
  - [3.2 Tree terminology](#32-tree-terminology)
  - [3.3 Types of trees](#33-types-of-trees)
  - [3.4 Tree traversal](#34-tree-traversal)
  - [3.5 Graphs](#35-graphs)
  - [3.6 Graph terminology](#36-graph-terminology)
  - [3.7 Types of graphs](#37-types-of-graphs)
  - [3.8 Representing a graph](#38-representing-a-graph)
  - [3.9 Graph traversal: BFS and DFS](#39-graph-traversal-bfs-and-dfs)
  - [3.10 HashMaps](#310-hashmaps)
- [Part 4: Algorithm Design and Analysis](#part-4-algorithm-design-and-analysis)
  - [4.1 Describing an algorithm: pseudocode and flowcharts](#41-describing-an-algorithm-pseudocode-and-flowcharts)
  - [4.2 Analyzing efficiency](#42-analyzing-efficiency)
  - [4.3 Divide and conquer](#43-divide-and-conquer)
  - [4.4 Sorting algorithms](#44-sorting-algorithms)
  - [4.5 Searching algorithms](#45-searching-algorithms)
- [Appendix A: Big-O Cheat Sheet](#appendix-a-big-o-cheat-sheet)
- [Appendix B: Java Collections Cheat Sheet](#appendix-b-java-collections-cheat-sheet)
- [Appendix C: Corrections to the Original Slides](#appendix-c-corrections-to-the-original-slides)

---

## About this guide
This guide combines the four course lessons (Foundations, Linear Data Structures, Non-Linear Data Structures, and Algorithm Design and Analysis) into one reference you can reread quickly.

**What changed from the original slides**
- All code is now **Java** (the slides used JavaScript). Every program was compiled and run with Java 25, and each **Output** box shows what that run actually printed. The code itself sticks to Java 17 features.
- Bugs in the slide code are fixed, and a few incorrect definitions are corrected. Appendix C lists every change.
- Sorting, searching, tree, graph and HashMap sections that only had pictures or "practice" slides now include full Java implementations.
- Added **Interview notes** callouts, and a cheat sheet of Big-O costs and Java collections at the end.

**How to use it**
- **First read:** go through the parts in order and type out the code yourself.
- **Revision:** read the **Key takeaways** box at the end of each part, then the cheat sheets in Appendices A and B.
- **Before an interview:** reread the **Interview notes** callouts and re-solve the code from memory.


---

# Part 1: Foundations

## 1.1 Data structures and data types

A **data structure** is a way of organizing and storing data in memory so that the operations you need (access, search, insert, delete) are fast.

A **data type** describes what kind of value a single variable can hold, and what you can do with it.

| | Data type | Data structure |
|---|---|---|
| What it is | The kind of a single value | A way to organize many values |
| Holds | One value (for example `int x = 5`) | A collection of values, possibly of different kinds |
| Examples | `int`, `double`, `char`, `boolean` | Array, linked list, stack, queue, tree, graph |

## 1.2 Why data structures matter

- **Faster operations:** each structure is designed to make certain operations fast. A hash map finds a key in O(1) on average, while a list needs O(n).
- **Scalability:** the right structure keeps a program fast as the data grows from 100 items to 100 million.
- **Memory use:** a good choice avoids wasted space. For example, a linked list allocates only what it needs, and a dynamic array grows in steps.
- **Reusability:** standard structures (Java's `ArrayList`, `HashMap`, `ArrayDeque`) are tested building blocks you don't rewrite.

## 1.3 Primitive and non-primitive types

**Primitive types** are the basic types built into the language. Each holds a single value, and its size is fixed. **Non-primitive (reference) types** are built from primitives, can hold many values, and their size can vary.

| Java primitive | Size | Range or notes |
|---|---|---|
| `byte` | 1 byte | -128 to 127 |
| `short` | 2 bytes | -32,768 to 32,767 |
| `int` | 4 bytes | about ±2.1 billion (`Integer.MAX_VALUE` = 2,147,483,647) |
| `long` | 8 bytes | about ±9.2 × 10^18 |
| `float` | 4 bytes | about 7 decimal digits of precision |
| `double` | 8 bytes | about 15 decimal digits of precision |
| `char` | 2 bytes | one UTF-16 character, for example `'x'` |
| `boolean` | JVM-dependent | `true` or `false` |

```java
int num = 56;
double price = 56851.3285;
char ch = 'x';
boolean ok = true;
int[] arr = {1, 2, 3};                    // non-primitive: an array object
List<Integer> list = new ArrayList<>();   // non-primitive: a collection object
```

> 💡 **Interview note:** `int` overflows silently: `Integer.MAX_VALUE + 1` becomes `-2147483648`. If sums or products can pass about 2 × 10^9, use `long`, and cast **before** multiplying: `(long) a * b`.

## 1.4 Linear and non-linear data structures

**Linear** structures store elements in a sequence, where each element has a previous and a next neighbour. Examples: array, linked list, stack, queue.

**Non-linear** structures let one element connect to several others, forming a hierarchy or a network. Examples: tree, graph.

```text
Array      [ 1 | 4 | 8 | 3 ]          index 0, 1, 2, 3 in contiguous memory
Linked     head -> [2] -> [8] -> [5] -> null
Stack      push/pop at the top only   (LIFO: last in, first out)
Queue      add at the rear, remove at the front   (FIFO: first in, first out)

Tree             2              Graph     1 --- 8
               /   \                      |   / |
              9     6                     3 -- 5 -- 9
                     \
                      5
```

| | Linear | Non-linear |
|---|---|---|
| Arrangement | Sequential | Hierarchical or networked |
| Traversal | One pass from start to end | Needs a strategy (DFS, BFS) |
| Implementation | Simpler | More complex, but models richer relationships |
| Good for | Ordered data, processing in sequence | Hierarchies, connections, relationships |

## 1.5 What is an algorithm?

An **algorithm** is a finite, step-by-step procedure that solves a specific problem. A good algorithm has:

- **Well-defined inputs and outputs:** you know what goes in and what comes out.
- **Clear, unambiguous steps:** each step means exactly one thing.
- **Finiteness:** it always stops after a finite number of steps.
- **Feasibility:** each step can actually be carried out with the available resources.
- **Language independence:** the same logic can be written in Java, Python or pseudocode.

## 1.6 Time complexity and Big-O

**Time complexity** describes how the number of steps grows as the input size **n** grows. **Big-O** notation keeps only the fastest-growing term and drops constants: `3n² + 5n + 2` is O(n²).

| Big-O | Name | Typical example | Steps for n = 1,000,000 |
|---|---|---|---|
| O(1) | Constant | Array access, hash map lookup | 1 |
| O(log n) | Logarithmic | Binary search, balanced BST lookup | about 20 |
| O(n) | Linear | One loop, linear search | 1,000,000 |
| O(n log n) | Linearithmic | Merge sort, heap sort, `Arrays.sort` | about 20,000,000 |
| O(n²) | Quadratic | Two nested loops, bubble sort | 10^12 (too slow) |
| O(2^n) | Exponential | All subsets, naive recursive Fibonacci | impossible |

**Rules for working out Big-O:**
- **Sequential steps add:** O(n) followed by O(n) is O(2n), which is O(n).
- **Nested loops multiply:** a loop of n inside a loop of n is O(n²).
- **Halving the problem each step** gives O(log n).
- **Drop constants and smaller terms:** O(n + log n) is O(n).
- **Different inputs keep different letters:** looping over array A and then array B is O(a + b), not O(n).

**`ComplexityExamples.java`**

```java
public class ComplexityExamples {

    // O(1): same work no matter how big the array is
    static int getElement(int[] arr, int i) {
        return arr[i];
    }

    // O(n): touches every element once
    static int sum(int[] arr) {
        int total = 0;
        for (int x : arr) total += x;
        return total;
    }

    // O(n): worst case checks every element
    static int linearSearch(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) return i;   // found
        }
        return -1;                            // not found
    }

    // O(log n): halves the search range every step (array must be sorted)
    static int binarySearch(int[] sorted, int target) {
        int low = 0, high = sorted.length - 1;
        while (low <= high) {
            int mid = low + (high - low) / 2; // avoids int overflow of (low + high)
            if (sorted[mid] == target) return mid;
            if (sorted[mid] < target) low = mid + 1;   // go right
            else high = mid - 1;                        // go left
        }
        return -1;
    }

    // O(n^2): a loop inside a loop over the same input
    static int countPairs(int[] arr) {
        int pairs = 0;
        for (int i = 0; i < arr.length; i++) {
            for (int j = i + 1; j < arr.length; j++) {
                pairs++;
            }
        }
        return pairs;
    }

    // Space O(n): the new array grows with n
    static int[] squares(int n) {
        int[] result = new int[n];
        for (int i = 0; i < n; i++) result[i] = i * i;
        return result;
    }

    public static void main(String[] args) {
        int[] arr = {1, 3, 5, 7, 9, 11};
        System.out.println("getElement(arr, 2)   = " + getElement(arr, 2));
        System.out.println("sum(arr)             = " + sum(arr));
        System.out.println("linearSearch(arr, 9) = " + linearSearch(arr, 9));
        System.out.println("binarySearch(arr, 7) = " + binarySearch(arr, 7));
        System.out.println("countPairs(arr)      = " + countPairs(arr));
        System.out.println("squares(5)           = " + java.util.Arrays.toString(squares(5)));
    }
}
```

**Output**

```text
getElement(arr, 2)   = 5
sum(arr)             = 36
linearSearch(arr, 9) = 4
binarySearch(arr, 7) = 3
countPairs(arr)      = 15
squares(5)           = [0, 1, 4, 9, 16]
```

> 💡 **Interview note:** a useful rule of thumb is that about 10^8 simple operations run in roughly one second. Use the input limits to guess the target complexity: n ≤ 10^5 usually needs O(n log n) or better, and n ≤ 20 allows O(2^n).

## 1.7 Space complexity

**Space complexity** is the extra memory an algorithm needs as n grows. Count the data structures you create and the depth of recursion. The input itself usually isn't counted.

| Space | Example |
|---|---|
| O(1) | A few variables, such as swapping in place or a running sum |
| O(log n) | The recursion stack of binary search or a balanced-tree walk |
| O(n) | A copy of the input, a hash map of n items, recursion n levels deep |
| O(n²) | An n × n matrix (for example a graph's adjacency matrix) |

```java
int sumAll(int[] a) {          // O(1) extra space: one variable
    int s = 0;
    for (int x : a) s += x;
    return s;
}

int[] copyOf(int[] a) {        // O(n) extra space: a new array of size n
    int[] b = new int[a.length];
    for (int i = 0; i < a.length; i++) b[i] = a[i];
    return b;
}

int depth(int n) {             // O(n) space: n stack frames before returning
    return n == 0 ? 0 : 1 + depth(n - 1);
}
```

> ### ✅ Key takeaways
>
> - A data structure organizes data so operations are efficient. A data type describes a single value.
> - Primitive types (`int`, `char`, `boolean`) hold one value. Non-primitive types (arrays, lists, objects) are built from them.
> - Linear structures form a sequence. Non-linear structures (trees, graphs) form hierarchies or networks.
> - Time complexity measures how steps grow with n, and space complexity measures how extra memory grows.
> - Know the order: O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2^n).


---

# Part 2: Linear Data Structures

## 2.1 Arrays

An **array** stores elements of the same type in **contiguous memory**. Indices start at 0, so an array of length 5 has indices 0 to 4. Because the elements are side by side, the address of any element can be calculated directly. That's why `arr[i]` is O(1).

In Java an array has a **fixed size** once created. JavaScript's arrays can grow, but Java's can't, so Java uses `ArrayList` when you need growth.

**`ArraysBasics.java`**

```java
import java.util.*;

public class ArraysBasics {
    public static void main(String[] args) {
        // 1. Declaring arrays (fixed size)
        String[] fruits = {"apple", "mango", "banana"};   // array literal
        int[] scores = new int[5];                         // 5 slots, all 0

        // 2. Accessing: index from the start, use length for the end
        System.out.println(fruits[0]);                     // apple
        System.out.println(fruits[fruits.length - 1]);     // banana (last)
        scores[2] = 90;

        // 3. Useful java.util.Arrays helpers
        int[] nums = {5, 2, 9, 1, 7};
        System.out.println(Arrays.toString(nums));         // print an array
        Arrays.sort(nums);                                 // [1, 2, 5, 7, 9]
        System.out.println(Arrays.toString(nums));
        System.out.println(Arrays.binarySearch(nums, 7));  // 3 (sorted arrays only)
        int[] bigger = Arrays.copyOf(nums, 7);             // [1, 2, 5, 7, 9, 0, 0]
        System.out.println(Arrays.toString(bigger));
        Arrays.fill(scores, -1);                           // every slot = -1
        System.out.println(Arrays.toString(scores));

        // 4. Dynamic array: ArrayList grows automatically
        List<String> list = new ArrayList<>(List.of("apple", "mango"));
        list.add("banana");              // add at end
        list.add(0, "kiwi");             // insert at index 0
        list.set(1, "grape");            // replace index 1
        list.remove("mango");            // remove by value
        System.out.println(list + " size=" + list.size());
        System.out.println(list.indexOf("banana") + " " + list.contains("kiwi"));
        Collections.reverse(list);
        System.out.println(list);
    }
}
```

**Output**

```text
apple
banana
[5, 2, 9, 1, 7]
[1, 2, 5, 7, 9]
3
[1, 2, 5, 7, 9, 0, 0]
[-1, -1, -1, -1, -1]
[kiwi, grape, banana] size=3
2 true
[banana, grape, kiwi]
```

| Operation on an array | Cost | Why |
|---|---|---|
| Read or write `arr[i]` | O(1) | Address is calculated directly |
| Search for a value | O(n) | Must check each element (O(log n) if sorted) |
| Insert or delete in the middle | O(n) | Later elements must shift |
| Add at the end of an `ArrayList` | O(1) amortized | Occasional O(n) resize |

> 💡 **Interview note:** Java doesn't support negative indices like Python's `arr[-1]`. Use `arr[arr.length - 1]` for the last element. Remember: arrays use `arr.length`, strings use `s.length()`, and lists use `list.size()`.

## 2.2 Dynamic arrays (how ArrayList works)

A **dynamic array** wraps a fixed array and keeps two numbers: **size** (elements stored) and **capacity** (slots available). When it's full, it allocates a bigger array, usually twice the size, and copies everything over.

```text
capacity 4:  [10, 20, 30, 40]                 size 4, full
pushback(50) -> allocate capacity 8, copy, then add:
             [10, 20, 30, 40, 50, _, _, _]    size 5
```

Doubling means that adding n elements copies at most about 2n elements in total, so each add costs **O(1) amortized** (on average), even though a single resize costs O(n).

**`DynamicArray.java`**

```java
public class DynamicArray {
    private int[] arr;       // internal storage
    private int size;        // number of elements actually stored
    private int capacity;    // length of the internal array

    public DynamicArray(int capacity) {
        this.capacity = capacity;
        this.size = 0;
        this.arr = new int[capacity];
    }

    public int get(int i) {
        checkIndex(i);
        return arr[i];
    }

    public void set(int i, int n) {
        checkIndex(i);
        arr[i] = n;
    }

    public void pushback(int n) {
        if (size == capacity) resize();   // grow BEFORE writing
        arr[size] = n;                    // size = first free slot
        size++;
    }

    public int popback() {
        if (size == 0) throw new IllegalStateException("array is empty");
        size--;
        return arr[size];
    }

    private void resize() {
        capacity *= 2;                    // doubling => O(1) amortized pushback
        int[] newArr = new int[capacity];
        for (int i = 0; i < size; i++) newArr[i] = arr[i];
        arr = newArr;
    }

    private void checkIndex(int i) {
        if (i < 0 || i >= size)           // compare with size, not capacity
            throw new IndexOutOfBoundsException("Index: " + i + ", Size: " + size);
    }

    public int getSize()     { return size; }
    public int getCapacity() { return capacity; }

    public static void main(String[] args) {
        DynamicArray da = new DynamicArray(1);
        da.pushback(10);
        da.pushback(20);                  // full -> capacity 2
        da.pushback(30);                  // full -> capacity 4
        System.out.println("size=" + da.getSize() + " capacity=" + da.getCapacity());
        System.out.println("get(2)=" + da.get(2));
        System.out.println("popback()=" + da.popback() + " size=" + da.getSize());
    }
}
```

**Output**

```text
size=3 capacity=4
get(2)=30
popback()=30 size=2
```

> 💡 **Interview note:** the two classic bugs are writing before resizing (an `ArrayIndexOutOfBoundsException`), and checking indices against `capacity` instead of `size`, which silently returns empty slots.

## 2.3 Two-dimensional arrays

A **2D array** is an array of arrays, usually pictured as a grid with **rows** and **columns**. A 3D array adds a third dimension, like layers in a cube. In Java, `int[][] grid = new int[rows][cols]` creates the whole grid at once.

Java rows can have different lengths (a **jagged array**), so loop with `grid[i].length`. A Java array holds only one type. For mixed data like `["Bar", 20, 60, "A"]`, create a small class or record instead.

**`TwoDArrays.java`**

```java
import java.util.*;

public class TwoDArrays {
    public static void main(String[] args) {
        // 1. Initializer list (literal)
        int[][] grid = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };

        // 2. Fill with loops
        int rows = 3, cols = 3, h = 0;
        int[][] sample = new int[rows][cols];
        for (int i = 0; i < rows; i++)
            for (int j = 0; j < cols; j++)
                sample[i][j] = h++;
        System.out.println(Arrays.deepToString(sample));

        // 3. Access: [row][column]
        System.out.println(grid[0][0] + " " + grid[1][2]);   // 1 6

        // 4. Traverse every cell
        for (int i = 0; i < grid.length; i++) {
            for (int j = 0; j < grid[i].length; j++) {        // use grid[i].length
                System.out.print(grid[i][j] + " ");
            }
            System.out.println();
        }

        // 5. Jagged array: rows can have different lengths
        int[][] jagged = new int[3][];
        jagged[0] = new int[]{1};
        jagged[1] = new int[]{2, 3};
        jagged[2] = new int[]{4, 5, 6};
        System.out.println(Arrays.deepToString(jagged));

        // 6. Growable 2D structure: List of Lists
        List<List<Integer>> data = new ArrayList<>();
        data.add(new ArrayList<>(List.of(24, 1)));
        data.add(new ArrayList<>(List.of(23, 2)));
        data.add(new ArrayList<>(List.of(25, 3)));   // add a row at the end
        data.get(1).add(99);                         // add to the end of row 1
        data.add(1, new ArrayList<>(List.of(30)));   // insert a row at index 1
        System.out.println(data);
        data.get(0).remove(data.get(0).size() - 1);  // remove last item of row 0
        data.remove(data.size() - 1);                // remove the last row
        data.remove(1);                              // remove row at index 1
        System.out.println(data);
    }
}
```

**Output**

```text
[[0, 1, 2], [3, 4, 5], [6, 7, 8]]
1 6
1 2 3 
4 5 6 
7 8 9 
[[1], [2, 3], [4, 5, 6]]
[[24, 1], [30], [23, 2, 99], [25, 3]]
[[24], [23, 2, 99]]
```

## 2.4 Matrix operations

- **Addition:** both matrices must have the same dimensions. `C[i][j] = A[i][j] + B[i][j]`.
- **Multiplication:** A (m × n) times B (n × p) gives C (m × p). Each cell is the **dot product of a row of A and a column of B**: `C[i][j] = Σ A[i][k] × B[k][j]`. The order matters: A × B is usually not B × A.
- **Transpose:** rows become columns. `T[j][i] = M[i][j]`, so a 2 × 3 matrix becomes 3 × 2.

```text
| 1 2 |   | 5 6 |   | 1×5 + 2×7   1×6 + 2×8 |   | 19 22 |
| 3 4 | × | 7 8 | = | 3×5 + 4×7   3×6 + 4×8 | = | 43 50 |
```

**`MatrixOps.java`**

```java
import java.util.Arrays;

public class MatrixOps {

    // C[i][j] = A[i][j] + B[i][j]      O(m*n)
    static int[][] add(int[][] a, int[][] b) {
        int m = a.length, n = a[0].length;
        if (m != b.length || n != b[0].length)
            throw new IllegalArgumentException("Matrices must have the same dimensions");
        int[][] c = new int[m][n];
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++)
                c[i][j] = a[i][j] + b[i][j];
        return c;
    }

    // C[i][j] = row i of A . column j of B      O(m*n*p)
    static int[][] multiply(int[][] a, int[][] b) {
        int m = a.length, n = a[0].length, p = b[0].length;
        if (n != b.length)
            throw new IllegalArgumentException("A's columns must equal B's rows");
        int[][] c = new int[m][p];
        for (int i = 0; i < m; i++)
            for (int j = 0; j < p; j++)
                for (int k = 0; k < n; k++)
                    c[i][j] += a[i][k] * b[k][j];
        return c;
    }

    // T[j][i] = M[i][j]: rows become columns      O(m*n)
    static int[][] transpose(int[][] mat) {
        int m = mat.length, n = mat[0].length;
        int[][] t = new int[n][m];
        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++)
                t[j][i] = mat[i][j];
        return t;
    }

    public static void main(String[] args) {
        int[][] a = {{1, 2}, {3, 4}};
        int[][] b = {{5, 6}, {7, 8}};
        int[][] e = {{1, 2, 3}, {4, 5, 6}};
        System.out.println("A + B = " + Arrays.deepToString(add(a, b)));
        System.out.println("A x B = " + Arrays.deepToString(multiply(a, b)));
        System.out.println("B x A = " + Arrays.deepToString(multiply(b, a)));
        System.out.println("E^T   = " + Arrays.deepToString(transpose(e)));
    }
}
```

**Output**

```text
A + B = [[6, 8], [10, 12]]
A x B = [[19, 22], [43, 50]]
B x A = [[23, 34], [31, 46]]
E^T   = [[1, 4], [2, 5], [3, 6]]
```

| Operation | Time | Extra space |
|---|---|---|
| Add / subtract | O(m × n) | O(m × n) for the result |
| Multiply | O(m × n × p), O(n³) when square | O(m × p) |
| Transpose | O(m × n) | O(m × n) (or O(1) in place for square matrices) |

## 2.5 Linked lists

A **linked list** is a chain of **nodes**. Each node stores its data and a reference (pointer) to the next node. The list keeps a reference to the first node, the **head**, and the last node points to `null`.

```text
head
 |
[ 2 | •]--> [ 3 | •]--> [ 5 | •]--> [ 7 | null]
 data next
```

**Why use one instead of an array?**
- **Dynamic size:** nodes are allocated one at a time, so the list never needs resizing.
- **Cheap insertion and deletion at a known spot:** O(1) once you hold the right node, because only pointers change and nothing shifts.
- **Trade-off:** no random access. Reaching the i-th element takes O(i) steps, and each node uses extra memory for its pointer.

### Types of linked lists

| Type | Structure | Use |
|---|---|---|
| Singly linked | Each node has `next` | Simplest; traversal in one direction |
| Doubly linked | Each node has `prev` and `next` | Move both ways; O(1) delete of a known node (used by LRU caches) |
| Circular | The last node points back to the head | Round-robin scheduling, playlists that loop |
| Circular doubly linked | Doubly linked, and the ends connect | Both directions, endless loop (Java's `LinkedList` uses a related design) |

### Singly linked list operations

```text
Insert 30 at position 4:     10 -> 20 -> 40 -> 50
1. Walk to the node BEFORE the spot (20)
2. newNode.next = prev.next          30 -> 40
3. prev.next = newNode         10 -> 20 -> 30 -> 40 -> 50

Delete position 2:           10 -> 20 -> 30
1. Walk to the node before it (10)
2. prev.next = prev.next.next        10 -> 30   (20 is garbage-collected)
```

**`SinglyLinkedList.java`**

```java
public class SinglyLinkedList {

    static class Node {
        int data;
        Node next;
        Node(int data) { this.data = data; }
    }

    Node head;   // first node (null when the list is empty)
    int size;

    // O(1): new node points at the old head, then becomes the head
    void insertAtHead(int value) {
        Node node = new Node(value);
        node.next = head;
        head = node;
        size++;
    }

    // O(n): walk to the last node (O(1) if you also keep a tail pointer)
    void append(int value) {
        Node node = new Node(value);
        if (head == null) {
            head = node;
        } else {
            Node cur = head;
            while (cur.next != null) cur = cur.next;
            cur.next = node;
        }
        size++;
    }

    // position is 1-based: 1 = new head, size + 1 = new tail      O(n)
    void insertAtPosition(int value, int position) {
        if (position < 1 || position > size + 1)
            throw new IndexOutOfBoundsException("Position out of bounds: " + position);
        if (position == 1) { insertAtHead(value); return; }
        Node prev = head;
        for (int i = 1; i < position - 1; i++) prev = prev.next;  // stop BEFORE the spot
        Node node = new Node(value);
        node.next = prev.next;   // 1. new node points to the rest of the list
        prev.next = node;        // 2. previous node points to the new node
        size++;
    }

    // O(1)
    void deleteAtHead() {
        if (head == null) return;
        head = head.next;        // old head is garbage-collected
        size--;
    }

    // O(n): need the second-to-last node
    void deleteAtEnd() {
        if (head == null) return;
        if (head.next == null) { head = null; size--; return; }
        Node cur = head;
        while (cur.next.next != null) cur = cur.next;
        cur.next = null;
        size--;
    }

    // position is 1-based      O(n)
    void deleteAtPosition(int position) {
        if (position < 1 || position > size)
            throw new IndexOutOfBoundsException("Position out of bounds: " + position);
        if (position == 1) { deleteAtHead(); return; }
        Node prev = head;
        for (int i = 1; i < position - 1; i++) prev = prev.next;
        prev.next = prev.next.next;   // skip over the node being deleted
        size--;
    }

    // O(n)
    boolean contains(int value) {
        for (Node cur = head; cur != null; cur = cur.next)
            if (cur.data == value) return true;
        return false;
    }

    // Classic interview question: reverse in place, O(n) time, O(1) space
    void reverse() {
        Node prev = null, cur = head;
        while (cur != null) {
            Node next = cur.next;   // save the rest
            cur.next = prev;        // flip the pointer
            prev = cur;             // move prev forward
            cur = next;             // move cur forward
        }
        head = prev;
    }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder();
        for (Node cur = head; cur != null; cur = cur.next) sb.append(cur.data).append(" -> ");
        return sb.append("null").toString();
    }

    public static void main(String[] args) {
        SinglyLinkedList list = new SinglyLinkedList();
        list.append(10);
        list.append(20);
        list.append(40);
        list.insertAtHead(5);
        list.insertAtPosition(30, 4);
        System.out.println("Built:          " + list);
        list.deleteAtHead();
        list.deleteAtEnd();
        list.deleteAtPosition(2);
        System.out.println("After deletes:  " + list + "  size=" + list.size);
        list.append(50);
        list.reverse();
        System.out.println("Reversed:       " + list);
        System.out.println("contains(30)?   " + list.contains(30));
    }
}
```

**Output**

```text
Built:          5 -> 10 -> 20 -> 30 -> 40 -> null
After deletes:  10 -> 30 -> null  size=2
Reversed:       50 -> 30 -> 10 -> null
contains(30)?   true
```

| Operation | Singly linked | With a tail pointer | Doubly linked |
|---|---|---|---|
| Insert at head | O(1) | O(1) | O(1) |
| Insert at end | O(n) | O(1) | O(1) |
| Delete at head | O(1) | O(1) | O(1) |
| Delete at end | O(n) | O(n) | O(1) |
| Insert or delete at position i | O(i) | O(i) | O(i) |
| Search | O(n) | O(n) | O(n) |

### Doubly linked list

**`DoublyLinkedList.java`**

```java
public class DoublyLinkedList {

    static class Node {
        int data;
        Node prev, next;
        Node(int data) { this.data = data; }
    }

    Node head, tail;

    void addFirst(int v) {                    // O(1)
        Node n = new Node(v);
        if (head == null) { head = tail = n; return; }
        n.next = head;
        head.prev = n;
        head = n;
    }

    void addLast(int v) {                     // O(1) thanks to the tail pointer
        Node n = new Node(v);
        if (tail == null) { head = tail = n; return; }
        n.prev = tail;
        tail.next = n;
        tail = n;
    }

    void removeLast() {                       // O(1): tail.prev gives the new tail
        if (tail == null) return;
        if (head == tail) { head = tail = null; return; }
        tail = tail.prev;
        tail.next = null;
    }

    void remove(Node n) {                     // O(1) when you already hold the node
        if (n.prev != null) n.prev.next = n.next; else head = n.next;
        if (n.next != null) n.next.prev = n.prev; else tail = n.prev;
    }

    String forward() {
        StringBuilder sb = new StringBuilder("null <-> ");
        for (Node c = head; c != null; c = c.next) sb.append(c.data).append(" <-> ");
        return sb.append("null").toString();
    }

    String backward() {
        StringBuilder sb = new StringBuilder();
        for (Node c = tail; c != null; c = c.prev) sb.append(c.data).append(" ");
        return sb.toString().trim();
    }

    public static void main(String[] args) {
        DoublyLinkedList d = new DoublyLinkedList();
        d.addLast(2); d.addLast(3); d.addLast(5); d.addFirst(1);
        System.out.println(d.forward());
        System.out.println("Backward: " + d.backward());
        d.remove(d.head.next);     // remove the node holding 2
        d.removeLast();            // remove 5
        System.out.println(d.forward());
    }
}
```

**Output**

```text
null <-> 1 <-> 2 <-> 3 <-> 5 <-> null
Backward: 5 3 2 1
null <-> 1 <-> 3 <-> null
```

> 💡 **Interview note:** linked-list bugs almost always come from the order of pointer updates or a missing `null` check. Draw boxes and arrows before coding. Test with an empty list, one node, and the first and last positions. A **dummy (sentinel) head node** often removes the special cases.

## 2.6 Stacks

A **stack** adds and removes elements at one end only, the **top**. It works as **LIFO (last in, first out)**, like a pile of plates: the last plate placed is the first one taken.

```text
push(10), push(20), push(30)       pop() -> 30
   |  30  |  <- top                  |  20  |  <- top
   |  20  |                          |  10  |
   |  10  |                          +------+
   +------+
```

| Operation | Meaning | Cost |
|---|---|---|
| `push(x)` | Add x on top | O(1) |
| `pop()` | Remove and return the top | O(1) |
| `peek()` | Return the top without removing it | O(1) |
| `isEmpty()` / `size()` | Check for emptiness / count elements | O(1) |

### Stack using an array

**`ArrayStack.java`**

```java
public class ArrayStack {
    private int[] items = new int[4];
    private int top = -1;                 // index of the top element; -1 = empty

    public void push(int x) {             // O(1) amortized
        if (top == items.length - 1)      // full: double the array
            items = java.util.Arrays.copyOf(items, items.length * 2);
        items[++top] = x;
    }

    public int pop() {                    // O(1)
        if (isEmpty()) throw new RuntimeException("Stack underflow");
        return items[top--];
    }

    public int peek() {                   // O(1)
        if (isEmpty()) throw new RuntimeException("Stack is empty");
        return items[top];
    }

    public boolean isEmpty() { return top == -1; }
    public int size()        { return top + 1; }
    public void clear()      { top = -1; }

    public static void main(String[] args) {
        ArrayStack s = new ArrayStack();
        s.push(10); s.push(20); s.push(30);
        System.out.println("Size: " + s.size());
        System.out.println("Peek: " + s.peek());
        System.out.println("Pop:  " + s.pop());
        System.out.println("Size after pop: " + s.size() + ", isEmpty: " + s.isEmpty());
    }
}
```

**Output**

```text
Size: 3
Peek: 30
Pop:  30
Size after pop: 2, isEmpty: false
```

### Stack using a linked list

The head of the list is the top of the stack, so push and pop are insert and delete at the head.

**`LinkedStack.java`**

```java
public class LinkedStack {

    static class Node {
        int data;
        Node next;
        Node(int data) { this.data = data; }
    }

    private Node top;    // the head of the list is the top of the stack
    private int size;

    public void push(int data) {          // O(1): insert at head
        Node n = new Node(data);
        n.next = top;
        top = n;
        size++;
    }

    public int pop() {                    // O(1): delete at head
        if (isEmpty()) throw new RuntimeException("Stack underflow");
        int value = top.data;
        top = top.next;
        size--;                           // keep size in sync
        return value;
    }

    public int peek() {
        if (isEmpty()) throw new RuntimeException("Stack is empty");
        return top.data;
    }

    public boolean isEmpty() { return top == null; }
    public int size()        { return size; }
    public void clear()      { top = null; size = 0; }

    public static void main(String[] args) {
        LinkedStack s = new LinkedStack();
        s.push(10); s.push(20); s.push(30);
        System.out.println("Top: " + s.peek());
        System.out.println("Popped: " + s.pop());
        System.out.println("Size: " + s.size());
    }
}
```

**Output**

```text
Top: 30
Popped: 30
Size: 2
```

**Applications of stacks:** function calls and recursion (the call stack), undo/redo in editors, browser back buttons, matching brackets, evaluating expressions (postfix notation), DFS and tree traversal without recursion, and "next greater element" problems (monotonic stacks).

## 2.7 Queues

A **queue** adds elements at the **rear** (enqueue) and removes them from the **front** (dequeue). It works as **FIFO (first in, first out)**, like people waiting in line.

```text
dequeue <-  [10][20][30][40][50]  <- enqueue
            front           rear
```

**Types of queues:**
- **Simple queue:** basic FIFO.
- **Circular queue:** an array where the rear wraps around to the front, so freed slots are reused.
- **Priority queue:** the element with the highest priority leaves first, regardless of arrival order (implemented with a heap).
- **Deque (double-ended queue):** add and remove at both ends, so it can act as a stack or a queue.

### Queue using a circular array

The slides used JavaScript's `array.shift()`, which shifts every element and costs **O(n)** per dequeue. A circular array keeps both operations O(1) by moving the `front` index instead of the elements.

```text
capacity 3, after enqueue 10, 20, 30, dequeue, enqueue 40:
index:   0    1    2
       [40] [20] [30]      front = 1, rear wraps to index 0
```

**`CircularQueue.java`**

```java
public class CircularQueue {
    private final int[] items;
    private int front = 0;   // index of the first element
    private int size = 0;

    public CircularQueue(int capacity) { items = new int[capacity]; }

    public void enqueue(int x) {                 // O(1): add at the rear
        if (isFull()) throw new RuntimeException("Queue overflow");
        int rear = (front + size) % items.length;  // wrap around the end
        items[rear] = x;
        size++;
    }

    public int dequeue() {                       // O(1): remove from the front
        if (isEmpty()) throw new RuntimeException("Queue underflow");
        int x = items[front];
        front = (front + 1) % items.length;
        size--;
        return x;
    }

    public int peek() {
        if (isEmpty()) throw new RuntimeException("Queue is empty");
        return items[front];
    }

    public boolean isEmpty() { return size == 0; }
    public boolean isFull()  { return size == items.length; }
    public int size()        { return size; }

    public static void main(String[] args) {
        CircularQueue q = new CircularQueue(3);
        q.enqueue(10); q.enqueue(20); q.enqueue(30);
        System.out.println("Front: " + q.peek() + ", isFull: " + q.isFull());
        System.out.println("Dequeued: " + q.dequeue());
        q.enqueue(40);                           // reuses the freed slot at index 0
        System.out.print("Drain: ");
        while (!q.isEmpty()) System.out.print(q.dequeue() + " ");
        System.out.println();
    }
}
```

**Output**

```text
Front: 10, isFull: true
Dequeued: 10
Drain: 20 30 40 
```

### Queue using a linked list

Keep two pointers: dequeue at `front` (the head) and enqueue at `rear` (the tail). Both operations are O(1).

**`LinkedQueue.java`**

```java
public class LinkedQueue {

    static class Node {
        int data;
        Node next;
        Node(int data) { this.data = data; }
    }

    private Node front, rear;   // remove at front, add at rear
    private int size;

    public void enqueue(int data) {           // O(1)
        Node n = new Node(data);
        if (isEmpty()) {
            front = rear = n;
        } else {
            rear.next = n;
            rear = n;
        }
        size++;
    }

    public int dequeue() {                    // O(1)
        if (isEmpty()) throw new RuntimeException("Queue underflow");
        int value = front.data;
        front = front.next;
        size--;
        if (front == null) rear = null;       // queue became empty
        return value;
    }

    public int peek() {
        if (isEmpty()) throw new RuntimeException("Queue is empty");
        return front.data;
    }

    public boolean isEmpty() { return size == 0; }
    public int size()        { return size; }

    public static void main(String[] args) {
        LinkedQueue q = new LinkedQueue();
        q.enqueue(10); q.enqueue(20); q.enqueue(30);
        System.out.println("Front: " + q.peek());
        System.out.println("Dequeued: " + q.dequeue());
        System.out.println("Queue size: " + q.size());
    }
}
```

**Output**

```text
Front: 10
Dequeued: 10
Queue size: 2
```

**Applications of queues:** task scheduling and CPU process queues, print queues, buffering data between producer and consumer, handling requests in servers, BFS on trees and graphs, and playlists.

## 2.8 Java's built-in stacks, queues and deques

In interviews and real code you'll use the built-in classes rather than writing your own.

| Need | Java class | Main methods |
|---|---|---|
| Stack | `Deque<T> s = new ArrayDeque<>()` | `push`, `pop`, `peek` |
| Queue | `Queue<T> q = new ArrayDeque<>()` | `offer`, `poll`, `peek` |
| Deque | `Deque<T> d = new ArrayDeque<>()` | `offerFirst/Last`, `pollFirst/Last`, `peekFirst/Last` |
| Priority queue (min-heap) | `new PriorityQueue<>()` | `offer`, `poll`, `peek` (O(log n), O(log n), O(1)) |
| Max-heap | `new PriorityQueue<>(Comparator.reverseOrder())` | same |

**`BuiltInCollections.java`**

```java
import java.util.*;

public class BuiltInCollections {

    // Stack application: are the brackets balanced?  O(n)
    static boolean isValid(String s) {
        Deque<Character> stack = new ArrayDeque<>();
        for (char c : s.toCharArray()) {
            if (c == '(') stack.push(')');
            else if (c == '[') stack.push(']');
            else if (c == '{') stack.push('}');
            else if (stack.isEmpty() || stack.pop() != c) return false;
        }
        return stack.isEmpty();
    }

    public static void main(String[] args) {
        // Stack (LIFO): use ArrayDeque, not the old Stack class
        Deque<Integer> stack = new ArrayDeque<>();
        stack.push(1); stack.push(2); stack.push(3);
        System.out.println("stack pop:  " + stack.pop() + ", peek: " + stack.peek());

        // Queue (FIFO)
        Queue<Integer> queue = new ArrayDeque<>();
        queue.offer(1); queue.offer(2); queue.offer(3);
        System.out.println("queue poll: " + queue.poll() + ", peek: " + queue.peek());

        // Deque: add and remove at both ends
        Deque<Integer> dq = new ArrayDeque<>();
        dq.offerFirst(2); dq.offerFirst(1); dq.offerLast(3); dq.offerLast(4);
        System.out.println("deque:      " + dq + " first=" + dq.peekFirst()
                + " last=" + dq.peekLast());
        dq.pollFirst(); dq.pollLast();
        System.out.println("deque now:  " + dq);

        // Priority queue: smallest first by default (a min-heap)
        PriorityQueue<Integer> minHeap = new PriorityQueue<>(List.of(5, 1, 8, 3));
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
        maxHeap.addAll(List.of(5, 1, 8, 3));
        System.out.println("minHeap poll: " + minHeap.poll() + ", maxHeap poll: " + maxHeap.poll());

        System.out.println("isValid(\"{[()]}\") = " + isValid("{[()]}"));
        System.out.println("isValid(\"([)]\")   = " + isValid("([)]"));
    }
}
```

**Output**

```text
stack pop:  3, peek: 2
queue poll: 1, peek: 2
deque:      [1, 2, 3, 4] first=1 last=4
deque now:  [2, 3]
minHeap poll: 1, maxHeap poll: 8
isValid("{[()]}") = true
isValid("([)]")   = false
```

> 💡 **Interview note:** avoid the old `Stack` class (it's synchronized and slower), and prefer `ArrayDeque` over `LinkedList` for queues. Use `offer`/`poll`/`peek`, which return `null` on an empty queue, rather than `add`/`remove`/`element`, which throw.

> ### ✅ Key takeaways
>
> - Arrays give O(1) access by index but O(n) insertion in the middle. `ArrayList` grows by doubling, so adding at the end is O(1) amortized.
> - A 2D array is an array of arrays: `grid[row][col]`. Matrix multiplication takes a row of A dotted with a column of B.
> - A linked list is a chain of nodes. Insertion and deletion are cheap once you hold the right node, but access by index is O(n).
> - A stack is LIFO (push and pop at the top). A queue is FIFO (enqueue at the rear, dequeue at the front). Both are O(1) per operation when implemented well.
> - In Java, use `ArrayDeque` for stacks, queues and deques, and `PriorityQueue` for heaps.


---

# Part 3: Non-Linear Data Structures

## 3.1 Trees

A **tree** is a hierarchy of **nodes** connected by **edges**. It has one **root**, every other node has exactly one **parent**, and there are no cycles. A tree with n nodes always has n - 1 edges.

**Why use trees?**
- They naturally model hierarchies: file systems, organization charts, HTML documents.
- **Balanced search trees** find, insert and delete in O(log n).
- **Binary search trees** keep elements in sorted order, which supports range queries.
- They grow and shrink dynamically, unlike fixed-size arrays.

## 3.2 Tree terminology

```text
                A              level 0   (root, depth 0, height 2)
              /   \
             B     C           level 1
            / \   / \
           D   E F   G         level 2   (leaves, height 0)
```

| Term | Meaning | In the example |
|---|---|---|
| Node | One element of the tree | A through G |
| Root | The topmost node, with no parent | A |
| Parent | A node directly above another | B is the parent of D and E |
| Child | A node directly below another | B and C are children of A |
| Siblings | Nodes with the same parent | D and E |
| Leaf | A node with no children | D, E, F, G |
| Internal node | A node with at least one child | A, B, C |
| Degree | The number of children a node has | A has degree 2, D has degree 0 |
| Level | Distance from the root, starting at 0 | B and C are on level 1 |
| Depth of a node | Number of edges from the root down to it | depth(D) = 2 |
| Height of a node | Number of edges on the longest path down to a leaf | height(A) = 2, height(D) = 0 |
| Subtree | A node together with all its descendants | B, D, E |

A tree node holds its **data** and **references** to its children. In a binary tree, those are `left` and `right`.

```java
class TreeNode {
    int val;
    TreeNode left, right;       // null when there is no child
    TreeNode(int val) { this.val = val; }
}
```

## 3.3 Types of trees

| Type | Rule | Search / insert / delete |
|---|---|---|
| **Binary tree** | Each node has at most 2 children | O(n) search (no ordering) |
| **Binary search tree (BST)** | Left subtree < node < right subtree, at every node | O(log n) average, O(n) worst |
| **AVL tree** | A BST where, at every node, the left and right subtree heights differ by at most 1 | O(log n) guaranteed |
| **B-tree** | Self-balancing; each node holds many sorted keys and has many children | O(log n), with few disk reads |

```text
Binary search tree:            40
                             /    \
                           14      55
                          /  \    /
                         4   34  49
                            /   /
                          15   47
In-order traversal gives sorted order: 4 14 15 34 40 47 49 55
```

### Binary search tree in Java

**`BST.java`**

```java
import java.util.*;

public class BST {

    static class Node {
        int val;
        Node left, right;
        Node(int val) { this.val = val; }
    }

    Node root;

    // Average O(log n), worst O(n) when the tree degenerates into a chain
    void insert(int val) { root = insert(root, val); }

    private Node insert(Node node, int val) {
        if (node == null) return new Node(val);
        if (val < node.val) node.left = insert(node.left, val);
        else if (val > node.val) node.right = insert(node.right, val);
        return node;                            // duplicates are ignored
    }

    boolean search(int val) {                   // iterative: O(h) time, O(1) space
        Node cur = root;
        while (cur != null) {
            if (val == cur.val) return true;
            cur = val < cur.val ? cur.left : cur.right;
        }
        return false;
    }

    void delete(int val) { root = delete(root, val); }

    private Node delete(Node node, int val) {
        if (node == null) return null;
        if (val < node.val) node.left = delete(node.left, val);
        else if (val > node.val) node.right = delete(node.right, val);
        else {
            if (node.left == null) return node.right;   // 0 or 1 child
            if (node.right == null) return node.left;
            Node succ = node.right;                     // 2 children: use the
            while (succ.left != null) succ = succ.left; // in-order successor
            node.val = succ.val;
            node.right = delete(node.right, succ.val);
        }
        return node;
    }

    // Lowest common ancestor in a BST (from the Oracle prep pack)
    int lca(int a, int b) {
        Node cur = root;
        while (cur != null) {
            if (a < cur.val && b < cur.val) cur = cur.left;
            else if (a > cur.val && b > cur.val) cur = cur.right;
            else return cur.val;                // the paths split here
        }
        throw new IllegalArgumentException("values not in tree");
    }

    void inorder(Node n, List<Integer> out) {   // a BST's in-order is sorted
        if (n == null) return;
        inorder(n.left, out); out.add(n.val); inorder(n.right, out);
    }

    public static void main(String[] args) {
        BST t = new BST();
        for (int v : new int[]{40, 14, 55, 4, 34, 49, 15, 47}) t.insert(v);
        List<Integer> out = new ArrayList<>();
        t.inorder(t.root, out);
        System.out.println("In-order (sorted): " + out);
        System.out.println("search(34)=" + t.search(34) + ", search(99)=" + t.search(99));
        System.out.println("LCA(4, 34)=" + t.lca(4, 34) + ", LCA(15, 47)=" + t.lca(15, 47));
        t.delete(14);
        out.clear(); t.inorder(t.root, out);
        System.out.println("After delete(14):  " + out);
    }
}
```

**Output**

```text
In-order (sorted): [4, 14, 15, 34, 40, 47, 49, 55]
search(34)=true, search(99)=false
LCA(4, 34)=14, LCA(15, 47)=40
After delete(14):  [4, 15, 34, 40, 47, 49, 55]
```

### AVL trees: keeping a BST balanced

If you insert sorted values (1, 2, 3, ...) into a plain BST, every node goes to the right and the tree becomes a linked list with O(n) operations. An **AVL tree** prevents this.

- **Balance factor** = height(left subtree) - height(right subtree). It must stay -1, 0 or +1 at every node.
- After an insertion, if a node's balance factor becomes +2 or -2, a **rotation** fixes it. There are four cases: LL, RR, LR and RL.

**`AVLTree.java`**

```java
public class AVLTree {

    static class Node {
        int val, height = 1;          // a leaf has height 1 in this implementation
        Node left, right;
        Node(int val) { this.val = val; }
    }

    static int h(Node n)       { return n == null ? 0 : n.height; }
    static int balance(Node n) { return n == null ? 0 : h(n.left) - h(n.right); }
    static void update(Node n) { n.height = 1 + Math.max(h(n.left), h(n.right)); }

    //       y              x
    //      / \            / \
    //     x   C   ==>    A   y
    //    / \                / \
    //   A   B              B   C
    static Node rotateRight(Node y) {
        Node x = y.left;
        y.left = x.right;
        x.right = y;
        update(y); update(x);
        return x;
    }

    static Node rotateLeft(Node x) {   // mirror image of rotateRight
        Node y = x.right;
        x.right = y.left;
        y.left = x;
        update(x); update(y);
        return y;
    }

    static Node insert(Node node, int val) {          // O(log n) guaranteed
        if (node == null) return new Node(val);
        if (val < node.val) node.left = insert(node.left, val);
        else if (val > node.val) node.right = insert(node.right, val);
        else return node;

        update(node);
        int bf = balance(node);
        if (bf > 1 && val < node.left.val) return rotateRight(node);          // LL
        if (bf < -1 && val > node.right.val) return rotateLeft(node);         // RR
        if (bf > 1) { node.left = rotateLeft(node.left); return rotateRight(node); }   // LR
        if (bf < -1) { node.right = rotateRight(node.right); return rotateLeft(node); } // RL
        return node;
    }

    static void preorder(Node n, StringBuilder sb) {
        if (n == null) return;
        sb.append(n.val).append(' ');
        preorder(n.left, sb); preorder(n.right, sb);
    }

    public static void main(String[] args) {
        Node root = null;
        for (int v = 1; v <= 7; v++) root = insert(root, v);   // sorted input!
        StringBuilder sb = new StringBuilder();
        preorder(root, sb);
        System.out.println("Pre-order: " + sb.toString().trim());
        System.out.println("Root: " + root.val + ", height: " + root.height
                + " (a plain BST would have height 7)");
    }
}
```

**Output**

```text
Pre-order: 4 2 1 3 6 5 7
Root: 4, height: 3 (a plain BST would have height 7)
```

### B-trees

A **B-tree** is a self-balancing **m-way** search tree. Each node holds many sorted keys and has up to m children, so the tree is very wide and very short. Every leaf is at the same depth. Because each node fits in one disk page, a search reads only a few pages. That's why **databases and file systems** use B-trees (and their variant, B+ trees) for indexes.

```text
                    [ 110 ]
                  /         \
          [ 35 | 65 ]       [ 130 | 180 ]
          /    |    \        /     |     \
    [10 20] [40 50] [70 80] [120] [140 160] [190]
```

## 3.4 Tree traversal

**Traversal** means visiting every node once. There are two families: **depth-first** (go down one branch fully before the next) and **breadth-first** (level by level).

| Traversal | Order | Use |
|---|---|---|
| Pre-order | Root, Left, Right | Copying a tree, serializing it, printing a directory listing |
| In-order | Left, Root, Right | Gives **sorted order** in a BST |
| Post-order | Left, Right, Root | Deleting a tree, calculating folder sizes, evaluating expressions |
| Level order (BFS) | Level by level, using a queue | Shortest paths, printing by level, "right side view" |

```text
                F
              /   \
             B     G
            / \     \
           A   D     I
              / \   /
             C   E H

Pre-order:   F B A D C E G I H
In-order:    A B C D E F G H I
Post-order:  A C E D B H I G F
Level order: F | B G | A D I | C E H
```

**`BinaryTree.java`**

```java
import java.util.*;

public class BinaryTree {

    static class TreeNode {
        char val;
        TreeNode left, right;
        TreeNode(char val) { this.val = val; }
    }

    // Depth-first traversals: each is O(n) time, O(h) stack space (h = height)
    static void preorder(TreeNode node, List<Character> out) {   // Root, Left, Right
        if (node == null) return;
        out.add(node.val);
        preorder(node.left, out);
        preorder(node.right, out);
    }

    static void inorder(TreeNode node, List<Character> out) {    // Left, Root, Right
        if (node == null) return;
        inorder(node.left, out);
        out.add(node.val);
        inorder(node.right, out);
    }

    static void postorder(TreeNode node, List<Character> out) {  // Left, Right, Root
        if (node == null) return;
        postorder(node.left, out);
        postorder(node.right, out);
        out.add(node.val);
    }

    // Breadth-first (level order) traversal uses a queue
    static List<List<Character>> levelOrder(TreeNode root) {
        List<List<Character>> levels = new ArrayList<>();
        if (root == null) return levels;
        Queue<TreeNode> q = new ArrayDeque<>();
        q.offer(root);
        while (!q.isEmpty()) {
            int count = q.size();                 // nodes on the current level
            List<Character> level = new ArrayList<>();
            for (int i = 0; i < count; i++) {
                TreeNode n = q.poll();
                level.add(n.val);
                if (n.left != null) q.offer(n.left);
                if (n.right != null) q.offer(n.right);
            }
            levels.add(level);
        }
        return levels;
    }

    // Height = edges on the longest root-to-leaf path (empty tree = -1)
    static int height(TreeNode node) {
        if (node == null) return -1;
        return 1 + Math.max(height(node.left), height(node.right));
    }

    static int countNodes(TreeNode node) {
        return node == null ? 0 : 1 + countNodes(node.left) + countNodes(node.right);
    }

    public static void main(String[] args) {
        //            F
        //          /   \
        //         B     G
        //        / \     \
        //       A   D     I
        //          / \   /
        //         C   E H
        TreeNode f = new TreeNode('F');
        f.left = new TreeNode('B');
        f.right = new TreeNode('G');
        f.left.left = new TreeNode('A');
        f.left.right = new TreeNode('D');
        f.left.right.left = new TreeNode('C');
        f.left.right.right = new TreeNode('E');
        f.right.right = new TreeNode('I');
        f.right.right.left = new TreeNode('H');

        List<Character> out = new ArrayList<>();
        preorder(f, out);  System.out.println("Pre-order:   " + out);
        out.clear(); inorder(f, out);   System.out.println("In-order:    " + out);
        out.clear(); postorder(f, out); System.out.println("Post-order:  " + out);
        System.out.println("Level order: " + levelOrder(f));
        System.out.println("Height: " + height(f) + ", Nodes: " + countNodes(f));
    }
}
```

**Output**

```text
Pre-order:   [F, B, A, D, C, E, G, I, H]
In-order:    [A, B, C, D, E, F, G, H, I]
Post-order:  [A, C, E, D, B, H, I, G, F]
Level order: [[F], [B, G], [A, D, I], [C, E, H]]
Height: 3, Nodes: 9
```

> 💡 **Interview note:** most tree problems are a recursive function that calls itself on `left` and `right` and combines the results. Always handle `node == null` first. Recursive traversals use O(h) stack space, where h is the height: O(log n) for a balanced tree and O(n) for a skewed one.

**Applications of trees:** BSTs for fast lookup in sorted sets (Java's `TreeMap` and `TreeSet` use red-black trees), B-trees in databases, **tries** for autocomplete and IP routing tables, syntax trees in compilers, and heaps for priority queues.

## 3.5 Graphs

A **graph** G = (V, E) is a set of **vertices** (nodes) V and **edges** E that connect pairs of vertices. Unlike a tree, a graph can have cycles, no root, and any number of connections per node. Social networks, maps, the web and dependency systems are all graphs.

## 3.6 Graph terminology

| Term | Meaning |
|---|---|
| Adjacent vertices | Two vertices joined by an edge |
| Adjacent edges | Two edges that share a vertex |
| Degree | Number of edges at a vertex. Directed graphs have **in-degree** and **out-degree** |
| Walk | Any sequence of vertices joined by edges, where repeats are allowed |
| Path | A walk with no repeated vertices |
| Cycle | A path that returns to its starting vertex (the only repeated vertex is the first and last) |
| Connected | There is a path between every pair of vertices |

## 3.7 Types of graphs

| Type | Definition |
|---|---|
| Finite / infinite | Finitely many / unboundedly many vertices and edges |
| Trivial graph | One vertex and no edges |
| Null (empty) graph | Vertices but no edges at all |
| Simple graph | No self-loops, and **at most one** edge between any pair of vertices |
| Multigraph | Several edges may connect the same pair of vertices |
| Pseudograph | A graph that allows self-loops (an edge from a vertex to itself) |
| Complete graph | A simple graph with an edge between **every** pair of vertices; n vertices give n(n - 1)/2 edges |
| Regular graph | Every vertex has the same degree |
| Weighted graph | Each edge has a weight (cost, distance, time) |
| Directed graph (digraph) | Edges have a direction: A → B doesn't imply B → A |
| Undirected graph | Edges work both ways |
| Connected / disconnected | A path exists between every pair / at least one pair has no path |
| Cyclic / acyclic | Contains at least one cycle / contains none |
| Directed acyclic graph (DAG) | Directed with no cycles; models task dependencies and course prerequisites |
| Subgraph | A subset of another graph's vertices and edges |

## 3.8 Representing a graph

```text
   0 --- 1 --- 3          Adjacency list            Adjacency matrix
   |     |                0: [1, 2]                    0 1 2 3 4 5
   2 --- 4 --- 5          1: [0, 3, 4]              0 [0 1 1 0 0 0]
                          2: [0, 4]                 1 [1 0 0 1 1 0]
                          3: [1]                    2 [1 0 0 0 1 0]
                          4: [1, 2, 5]              3 [0 1 0 0 0 0]
                          5: [4]                    4 [0 1 1 0 0 1]
                                                    5 [0 0 0 0 1 0]
```

| | Adjacency list | Adjacency matrix |
|---|---|---|
| Idea | For each vertex, a list of its neighbours | A V × V grid; `m[u][v]` = 1 (or the weight) if there's an edge |
| Space | O(V + E) | O(V²) |
| Is there an edge u to v? | O(degree of u) | O(1) |
| Visit all neighbours of u | O(degree of u) | O(V) |
| Best for | **Sparse graphs (most real graphs and interview problems)** | Dense graphs, or quick edge checks |

For weighted graphs, store pairs in the list (`List<int[]>` holding `{neighbour, weight}`), or the weight in the matrix cell instead of 1.

## 3.9 Graph traversal: BFS and DFS

**Breadth-first search (BFS)** explores the graph in rings: first the start vertex, then all its neighbours, then their neighbours, and so on. It uses a **queue (FIFO)**.
1. Mark the start vertex as visited and add it to the queue.
2. Remove the vertex at the front of the queue and process it.
3. Add each unvisited neighbour to the queue and mark it visited.
4. Repeat until the queue is empty.

**Depth-first search (DFS)** goes as deep as possible along one path, then **backtracks** to the most recent vertex with unexplored neighbours. It uses a **stack (LIFO)**, either explicitly or through recursion.
1. Push the start vertex onto the stack.
2. Pop the top vertex. If it's already visited, skip it. Otherwise mark it visited and process it.
3. Push its unvisited neighbours.
4. Repeat until the stack is empty.

**`Graph.java`**

```java
import java.util.*;

public class Graph {
    private final int n;
    private final List<List<Integer>> adj = new ArrayList<>();   // adjacency list

    Graph(int n) {
        this.n = n;
        for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    }

    void addEdge(int u, int v) {        // undirected: store both directions
        adj.get(u).add(v);
        adj.get(v).add(u);
    }

    // BFS: queue, visits nodes level by level. O(V + E)
    List<Integer> bfs(int start) {
        List<Integer> order = new ArrayList<>();
        boolean[] visited = new boolean[n];
        Queue<Integer> q = new ArrayDeque<>();
        visited[start] = true;          // mark when ADDED, so nothing is queued twice
        q.offer(start);
        while (!q.isEmpty()) {
            int u = q.poll();
            order.add(u);
            for (int v : adj.get(u)) {
                if (!visited[v]) {
                    visited[v] = true;
                    q.offer(v);
                }
            }
        }
        return order;
    }

    // DFS (recursive): go as deep as possible, then backtrack. O(V + E)
    List<Integer> dfs(int start) {
        List<Integer> order = new ArrayList<>();
        dfsHelper(start, new boolean[n], order);
        return order;
    }

    private void dfsHelper(int u, boolean[] visited, List<Integer> order) {
        visited[u] = true;
        order.add(u);
        for (int v : adj.get(u))
            if (!visited[v]) dfsHelper(v, visited, order);
    }

    // DFS (iterative): an explicit stack (LIFO) replaces the call stack
    List<Integer> dfsIterative(int start) {
        List<Integer> order = new ArrayList<>();
        boolean[] visited = new boolean[n];
        Deque<Integer> stack = new ArrayDeque<>();
        stack.push(start);
        while (!stack.isEmpty()) {
            int u = stack.pop();
            if (visited[u]) continue;           // already seen: skip it
            visited[u] = true;
            order.add(u);
            List<Integer> nbrs = adj.get(u);
            for (int i = nbrs.size() - 1; i >= 0; i--)   // reverse keeps the same
                if (!visited[nbrs.get(i)]) stack.push(nbrs.get(i)); // order as recursion
        }
        return order;
    }

    // Shortest path in an UNWEIGHTED graph = BFS distance
    int[] distances(int start) {
        int[] dist = new int[n];
        Arrays.fill(dist, -1);
        dist[start] = 0;
        Queue<Integer> q = new ArrayDeque<>(List.of(start));
        while (!q.isEmpty()) {
            int u = q.poll();
            for (int v : adj.get(u))
                if (dist[v] == -1) { dist[v] = dist[u] + 1; q.offer(v); }
        }
        return dist;
    }

    public static void main(String[] args) {
        //   0 --- 1 --- 3
        //   |     |
        //   2 --- 4 --- 5
        Graph g = new Graph(6);
        int[][] edges = {{0, 1}, {0, 2}, {1, 3}, {1, 4}, {2, 4}, {4, 5}};
        for (int[] e : edges) g.addEdge(e[0], e[1]);

        // The same graph as an adjacency matrix
        int[][] matrix = new int[6][6];
        for (int[] e : edges) { matrix[e[0]][e[1]] = 1; matrix[e[1]][e[0]] = 1; }

        System.out.println("Adjacency list:  " + g.adj);
        System.out.println("Matrix row 1:    " + Arrays.toString(matrix[1]));
        System.out.println("BFS from 0:      " + g.bfs(0));
        System.out.println("DFS from 0:      " + g.dfs(0));
        System.out.println("DFS (iterative): " + g.dfsIterative(0));
        System.out.println("Distances from 0:" + Arrays.toString(g.distances(0)));
    }
}
```

**Output**

```text
Adjacency list:  [[1, 2], [0, 3, 4], [0, 4], [1], [1, 2, 5], [4]]
Matrix row 1:    [1, 0, 0, 1, 1, 0]
BFS from 0:      [0, 1, 2, 3, 4, 5]
DFS from 0:      [0, 1, 3, 4, 2, 5]
DFS (iterative): [0, 1, 3, 4, 2, 5]
Distances from 0:[0, 1, 1, 2, 2, 3]
```

| | BFS | DFS |
|---|---|---|
| Data structure | Queue | Stack or recursion |
| Order | Level by level | One branch as deep as possible |
| Time / space | O(V + E) / O(V) | O(V + E) / O(V) |
| Best for | **Shortest path in unweighted graphs**, nearest items, levels | Detecting cycles, topological sort, connected components, mazes, backtracking |

> 💡 **Interview note:** always keep a `visited` set or array, or a graph with a cycle loops forever. In BFS, mark a vertex visited when you **add** it to the queue, not when you remove it, so no vertex is queued twice. Grids are graphs too: each cell's neighbours are up, down, left and right.

**Applications of graphs:** social networks (friend suggestions), maps and GPS routing (shortest paths), web crawling and page ranking, dependency resolution (build systems and package managers use topological sort), network routing, and recommendation engines.

## 3.10 HashMaps

A **HashMap** stores **key-value pairs** and finds a value by its key in **O(1) average time**.

**Characteristics:**
- Keys are unique; putting an existing key replaces its value.
- A **hash function** turns each key into an array index.
- Iteration order isn't guaranteed (use `LinkedHashMap` for insertion order or `TreeMap` for sorted order).
- Collisions are handled internally, and the table resizes itself as it fills up.
- Java's `HashMap` allows one `null` key and any number of `null` values.
- There's no access by position (no "3rd entry"); you look things up by key.

### How it works inside

```text
put("Sara", 23):  "Sara".hashCode() = 2569501    2569501 % 8 = 5  -> bucket 5
put("Mia", 31):   "Mia".hashCode()  = 77349      77349 % 8   = 5  -> bucket 5 (collision!)

bucket 0: null
bucket 1: null
bucket 2: [Ravi=30] -> null
  ...
bucket 5: [Mia=31] -> [Sara=23] -> null     <- both chained in one linked list
bucket 6: null
bucket 7: [Jack=25] -> null
```

1. **Underlying array:** an array of "buckets".
2. **Index calculation:** `index = hash(key) % arrayLength`.
3. **Collisions:** different keys can land in the same bucket. **Separate chaining** keeps a linked list of entries in each bucket.
4. **put:** find the bucket and walk its chain. If the key exists, update its value; otherwise add a new entry.
5. **get:** find the bucket, walk the chain, and compare keys with `equals()`.
6. **remove:** find the entry and unlink it from the chain.
7. **Resize and rehash:** when size exceeds capacity × **load factor** (0.75 in Java), double the array and re-insert every entry, because each index depends on the array length.

**`MyHashMap.java`**

```java
public class MyHashMap<K, V> {

    private static class Entry<K, V> {      // one node in a bucket's linked list
        final K key;
        V value;
        Entry<K, V> next;
        Entry(K key, V value, Entry<K, V> next) {
            this.key = key; this.value = value; this.next = next;
        }
    }

    private Entry<K, V>[] buckets;          // 1. the underlying array
    private int size;
    private static final double LOAD_FACTOR = 0.75;

    @SuppressWarnings({"unchecked", "rawtypes"})
    public MyHashMap() { buckets = (Entry<K, V>[]) new Entry[8]; }

    private int indexFor(K key, int length) {          // 2. hash -> bucket index
        int h = (key == null) ? 0 : key.hashCode();
        return (h & 0x7fffffff) % length;              // clear the sign bit
    }

    public void put(K key, V value) {                  // average O(1)
        int i = indexFor(key, buckets.length);
        for (Entry<K, V> e = buckets[i]; e != null; e = e.next) {
            if (java.util.Objects.equals(e.key, key)) {
                e.value = value;                       // key exists: update
                return;
            }
        }
        buckets[i] = new Entry<>(key, value, buckets[i]); // 3. collision: chain it
        size++;
        if (size > LOAD_FACTOR * buckets.length) resize();
    }

    public V get(K key) {                              // average O(1)
        int i = indexFor(key, buckets.length);
        for (Entry<K, V> e = buckets[i]; e != null; e = e.next)
            if (java.util.Objects.equals(e.key, key)) return e.value;
        return null;
    }

    public boolean containsKey(K key) {
        int i = indexFor(key, buckets.length);
        for (Entry<K, V> e = buckets[i]; e != null; e = e.next)
            if (java.util.Objects.equals(e.key, key)) return true;
        return false;
    }

    public V remove(K key) {                           // average O(1)
        int i = indexFor(key, buckets.length);
        Entry<K, V> prev = null;
        for (Entry<K, V> e = buckets[i]; e != null; prev = e, e = e.next) {
            if (java.util.Objects.equals(e.key, key)) {
                if (prev == null) buckets[i] = e.next; // unlink from the chain
                else prev.next = e.next;
                size--;
                return e.value;
            }
        }
        return null;
    }

    @SuppressWarnings({"unchecked", "rawtypes"})
    private void resize() {                            // 4. resize and rehash
        Entry<K, V>[] old = buckets;
        buckets = (Entry<K, V>[]) new Entry[old.length * 2];
        for (Entry<K, V> head : old) {
            for (Entry<K, V> e = head; e != null; e = e.next) {
                int i = indexFor(e.key, buckets.length);
                buckets[i] = new Entry<>(e.key, e.value, buckets[i]);
            }
        }
    }

    public int size() { return size; }

    public static void main(String[] args) {
        MyHashMap<String, Integer> ages = new MyHashMap<>();
        ages.put("Jack", 24);
        ages.put("Sara", 23);
        ages.put("Jack", 25);                 // update, not a new entry
        for (int i = 0; i < 20; i++) ages.put("user" + i, i);   // forces resizes
        System.out.println("Jack -> " + ages.get("Jack"));
        System.out.println("containsKey(Sara) = " + ages.containsKey("Sara"));
        System.out.println("remove(Sara) = " + ages.remove("Sara") + ", get(Sara) = " + ages.get("Sara"));
        System.out.println("size = " + ages.size());
    }
}
```

**Output**

```text
Jack -> 25
containsKey(Sara) = true
remove(Sara) = 23, get(Sara) = null
size = 21
```

### Java's HashMap API

| JavaScript `Map` (slides) | Java `HashMap` | Notes |
|---|---|---|
| `new Map()` | `new HashMap<>()` | |
| `set(k, v)` | `put(k, v)` | Returns the old value, or `null` |
| `get(k)` | `get(k)` / `getOrDefault(k, d)` | `get` returns `null` if missing |
| `has(k)` | `containsKey(k)` | Also `containsValue(v)`, which is O(n) |
| `delete(k)` | `remove(k)` | |
| `clear()` / `size` | `clear()` / `size()` | |
| `keys()` / `values()` / `entries()` | `keySet()` / `values()` / `entrySet()` | |
| `forEach(fn)` | `forEach((k, v) -> ...)` | |
| (none) | `putIfAbsent`, `merge`, `computeIfAbsent`, `replace` | Very useful in interviews |

**`HashMapDemo.java`**

```java
import java.util.*;

public class HashMapDemo {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();      // create

        map.put("apple", 3);                             // add / overwrite
        map.put("banana", 5);
        map.putIfAbsent("apple", 100);                   // ignored: key exists
        System.out.println(map.get("apple"));            // 3
        System.out.println(map.get("cherry"));           // null (missing key)
        System.out.println(map.getOrDefault("cherry", 0));  // 0
        System.out.println(map.containsKey("banana") + " " + map.containsValue(5));

        map.replace("banana", 6);                        // only if key exists
        map.merge("apple", 1, Integer::sum);             // apple = 3 + 1
        map.remove("banana");
        System.out.println(map + " size=" + map.size());

        // Iterate: keys, values, or entries
        map.put("kiwi", 2);
        for (Map.Entry<String, Integer> e : map.entrySet())
            System.out.println("  " + e.getKey() + " = " + e.getValue());
        map.forEach((k, v) -> System.out.print(k + ":" + v + " "));
        System.out.println();

        // Pattern 1: frequency count
        Map<Character, Integer> freq = new HashMap<>();
        for (char c : "banana".toCharArray()) freq.merge(c, 1, Integer::sum);
        System.out.println("freq(banana) = " + freq);

        // Pattern 2: grouping (Group Anagrams)
        Map<String, List<String>> groups = new HashMap<>();
        for (String w : List.of("eat", "tea", "tan", "ate", "nat")) {
            char[] cs = w.toCharArray();
            Arrays.sort(cs);
            groups.computeIfAbsent(new String(cs), k -> new ArrayList<>()).add(w);
        }
        System.out.println("anagram groups = " + groups.values());

        // Pattern 3: Two Sum in O(n)
        int[] nums = {2, 7, 11, 15};
        int target = 9;
        Map<Integer, Integer> seen = new HashMap<>();    // value -> index
        for (int i = 0; i < nums.length; i++) {
            Integer j = seen.get(target - nums[i]);
            if (j != null) { System.out.println("twoSum -> [" + j + ", " + i + "]"); break; }
            seen.put(nums[i], i);
        }

        map.clear();
        System.out.println("after clear: " + map.isEmpty());
    }
}
```

**Output**

```text
3
null
0
true true
{apple=4} size=1
  apple = 4
  kiwi = 2
apple:4 kiwi:2 
freq(banana) = {a=3, b=1, n=2}
anagram groups = [[eat, tea, ate], [tan, nat]]
twoSum -> [0, 1]
after clear: true
```

| Operation | Average | Worst case |
|---|---|---|
| `put` / `get` / `remove` / `containsKey` | O(1) | O(log n) in Java 8+ (long chains become red-black trees), O(n) in a simple implementation |
| Iterate all entries | O(n + capacity) | |

> 💡 **Interview note:** a hash map is the most common tool for turning an O(n²) brute force into O(n): Two Sum, counting frequencies, grouping anagrams, detecting duplicates. If you use your own class as a key, override **both** `equals()` and `hashCode()` consistently.

> ### ✅ Key takeaways
>
> - A tree is a hierarchy with one root, no cycles, and n - 1 edges. Know root, parent, child, leaf, depth and height.
> - BST: left < node < right. Operations take O(h), which is O(log n) when balanced (AVL, red-black) and O(n) when skewed.
> - Traversals: pre-order (root first), in-order (sorted in a BST), post-order (root last), level order (a queue).
> - A graph is G = (V, E). Use an adjacency list for sparse graphs. BFS uses a queue and finds shortest paths in unweighted graphs; DFS uses a stack or recursion and explores deeply.
> - A HashMap hashes keys to bucket indices, handles collisions with chaining, and resizes at a load factor of 0.75. It gives O(1) average put, get and remove.


---

# Part 4: Algorithm Design and Analysis

## 4.1 Describing an algorithm: pseudocode and flowcharts

**Pseudocode** describes an algorithm's logic in plain, structured language, without the syntax of a real programming language. It helps you plan, communicate with others, and catch logic errors before coding. In an interview, talking through pseudocode before you write Java shows the interviewer your plan.

**Rules for good pseudocode:**
- Keep it simple, and use one consistent format.
- Describe the logic clearly, using control structures (IF / ELSE, WHILE, FOR).
- Use consistent, meaningful variable names.
- Put the steps in logical order, add comments where needed, then review and refine.

```text
ALGORITHM BinarySearch(A, target)
    low <- 0, high <- length(A) - 1
    WHILE low <= high
        mid <- (low + high) / 2
        IF A[mid] = target THEN RETURN mid
        ELSE IF A[mid] < target THEN low <- mid + 1
        ELSE high <- mid - 1
    RETURN -1
```

A **flowchart** shows the same logic visually: ovals for start and end, rectangles for steps, diamonds for decisions (with TRUE and FALSE branches), and arrows for the flow.

## 4.2 Analyzing efficiency

- **Time and space complexity:** how running time and memory grow with n (see Part 1).
- **Best, average and worst case:** linear search finds the target first in the best case, O(1), but checks everything in the worst case, O(n). Interviews usually ask about the **worst case**, unless an average case is the standard answer, as with hash maps and quick sort.
- **Amortized analysis:** the average cost per operation over a long sequence. A dynamic array's resize costs O(n) occasionally, but pushback is O(1) amortized.
- **Empirical analysis:** measuring actual running time on real inputs. It complements the theory, since constants and caching matter in practice.
- **Constants and lower-order terms:** dropped in Big-O, but they matter for small inputs. That's why insertion sort beats merge sort on tiny arrays.

## 4.3 Divide and conquer

**Divide and conquer** solves a problem in three steps:
1. **Divide** it into smaller subproblems of the same type.
2. **Conquer** each subproblem, usually recursively, until it's small enough to solve directly.
3. **Combine** the sub-solutions into the full answer.

Examples are merge sort, quick sort and binary search. The benefits are efficiency (often O(n log n) instead of O(n²)), simpler reasoning, and subproblems that can run in parallel.

```text
Merge sort on [6 3 9 5 2 8 7 1]:
divide:   [6 3 9 5]          [2 8 7 1]
          [6 3]  [9 5]       [2 8]  [7 1]
          [6][3] [9][5]      [2][8] [7][1]
combine:  [3 6]  [5 9]       [2 8]  [1 7]
          [3 5 6 9]          [1 2 7 8]
          [1 2 3 5 6 7 8 9]
```

## 4.4 Sorting algorithms

Sorting puts elements in order, usually ascending. Sorted data makes searching (binary search), removing duplicates and merging much easier. The right algorithm depends on the data size, how sorted it already is, memory limits, and whether you need **stability**: a stable sort keeps equal elements in their original order.

### Bubble sort

Repeatedly compare **adjacent** elements and swap them if they're in the wrong order. After each pass, the largest remaining element "bubbles" to the end. Stop early if a pass makes no swaps.

**`BubbleSort.java`**

```java
import java.util.Arrays;

public class BubbleSort {
    // Swap neighbours that are out of order; the largest "bubbles" to the end.
    static void bubbleSort(int[] a) {
        int n = a.length;
        for (int i = 0; i < n - 1; i++) {
            boolean swapped = false;
            for (int j = 0; j < n - 1 - i; j++) {     // last i items already sorted
                if (a[j] > a[j + 1]) {
                    int t = a[j]; a[j] = a[j + 1]; a[j + 1] = t;
                    swapped = true;
                }
            }
            if (!swapped) break;                       // no swaps: already sorted
        }
    }

    public static void main(String[] args) {
        int[] a = {5, 1, 4, 2, 8};
        bubbleSort(a);
        System.out.println(Arrays.toString(a));
    }
}
```

**Output**

```text
[1, 2, 4, 5, 8]
```

**Time:** O(n²) average and worst, O(n) best (already sorted, thanks to the `swapped` check). **Space:** O(1). **Stable:** yes.

### Selection sort

Find the **minimum** of the unsorted part and swap it to the front of that part. The sorted section grows by one each pass.

**`SelectionSort.java`**

```java
import java.util.Arrays;

public class SelectionSort {
    // Find the minimum of the unsorted part and swap it to the front.
    static void selectionSort(int[] a) {
        int n = a.length;
        for (int i = 0; i < n - 1; i++) {
            int min = i;
            for (int j = i + 1; j < n; j++)
                if (a[j] < a[min]) min = j;
            int t = a[i]; a[i] = a[min]; a[min] = t;   // at most n - 1 swaps
        }
    }

    public static void main(String[] args) {
        int[] a = {64, 25, 12, 22, 11};
        selectionSort(a);
        System.out.println(Arrays.toString(a));
    }
}
```

**Output**

```text
[11, 12, 22, 25, 64]
```

**Time:** O(n²) in every case. **Space:** O(1). **Stable:** no. It does at most n - 1 swaps, which helps when writes are expensive.

### Insertion sort

Build the sorted part one item at a time: take the next item and shift larger items right until its place opens up, like sorting playing cards in your hand.

**`InsertionSort.java`**

```java
import java.util.Arrays;

public class InsertionSort {
    // Take the next item and slide it left into its place, like sorting cards.
    static void insertionSort(int[] a) {
        for (int i = 1; i < a.length; i++) {
            int key = a[i];
            int j = i - 1;
            while (j >= 0 && a[j] > key) {
                a[j + 1] = a[j];       // shift bigger items one step right
                j--;
            }
            a[j + 1] = key;            // drop the key into the gap
        }
    }

    public static void main(String[] args) {
        int[] a = {12, 11, 13, 5, 6};
        insertionSort(a);
        System.out.println(Arrays.toString(a));
    }
}
```

**Output**

```text
[5, 6, 11, 12, 13]
```

**Time:** O(n²) worst, O(n) best (nearly sorted data). **Space:** O(1). **Stable:** yes. It's very fast on small or nearly sorted arrays, so Java's built-in sort uses it for small pieces.

### Merge sort

Divide and conquer: split the array in half, sort each half recursively, then **merge** the two sorted halves by repeatedly taking the smaller front element.

**`MergeSort.java`**

```java
import java.util.Arrays;

public class MergeSort {
    // Divide: split in half. Conquer: sort each half. Combine: merge them.
    static void mergeSort(int[] a, int lo, int hi) {   // sorts a[lo..hi]
        if (lo >= hi) return;                          // 0 or 1 element
        int mid = lo + (hi - lo) / 2;
        mergeSort(a, lo, mid);
        mergeSort(a, mid + 1, hi);
        merge(a, lo, mid, hi);
    }

    static void merge(int[] a, int lo, int mid, int hi) {
        int[] tmp = new int[hi - lo + 1];
        int i = lo, j = mid + 1, k = 0;
        while (i <= mid && j <= hi)
            tmp[k++] = (a[i] <= a[j]) ? a[i++] : a[j++];  // <= keeps it stable
        while (i <= mid) tmp[k++] = a[i++];                // copy leftovers
        while (j <= hi)  tmp[k++] = a[j++];
        System.arraycopy(tmp, 0, a, lo, tmp.length);
    }

    public static void main(String[] args) {
        int[] a = {6, 3, 9, 5, 2, 8, 7, 1};
        mergeSort(a, 0, a.length - 1);
        System.out.println(Arrays.toString(a));
    }
}
```

**Output**

```text
[1, 2, 3, 5, 6, 7, 8, 9]
```

**Time:** O(n log n) in every case (log n levels, each merged in O(n)). **Space:** O(n) for the temporary arrays. **Stable:** yes. Also works well for linked lists and for data too large for memory (external sorting).

### Quick sort

Choose a **pivot**, **partition** the array so smaller elements go left of it and larger ones right, which puts the pivot in its final place, then recurse on each side.

**`QuickSort.java`**

```java
import java.util.Arrays;

public class QuickSort {
    // Pick a pivot, put smaller items left and larger right, recurse on each side.
    static void quickSort(int[] a, int lo, int hi) {
        if (lo >= hi) return;
        int p = partition(a, lo, hi);
        quickSort(a, lo, p - 1);
        quickSort(a, p + 1, hi);
    }

    // Lomuto partition: the last element is the pivot
    static int partition(int[] a, int lo, int hi) {
        int pivot = a[hi];
        int i = lo;                            // next slot for an item < pivot
        for (int j = lo; j < hi; j++) {
            if (a[j] < pivot) { swap(a, i, j); i++; }
        }
        swap(a, i, hi);                        // pivot lands in its final place
        return i;
    }

    static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }

    public static void main(String[] args) {
        int[] a = {7, -2, 4, 1, 6, 5, 0, -4, 2};
        quickSort(a, 0, a.length - 1);
        System.out.println(Arrays.toString(a));
    }
}
```

**Output**

```text
[-4, -2, 0, 1, 2, 4, 5, 6, 7]
```

**Time:** O(n log n) average, O(n²) worst (when the pivot is always the smallest or largest, as with sorted input and a last-element pivot). A random pivot avoids the worst case in practice. **Space:** O(log n) recursion on average. **Stable:** no. It's usually the fastest in practice, thanks to good cache behaviour.

### Heap sort

Build a **max-heap**: an array viewed as a complete binary tree where each parent is at least as large as its children. For index i, the children are at `2i + 1` and `2i + 2`. Then repeatedly swap the root (the maximum) to the end and **heapify** the rest.

```text
array [8, 3, 2, 7, 9, 1, 4] as a tree:      after building the max-heap:
              8                                        9
            /   \                                    /   \
           3     2                                  8     4
          / \   / \                                / \   / \
         7   9 1   4                              7   3 1   2
```

**`HeapSort.java`**

```java
import java.util.Arrays;

public class HeapSort {
    // Build a max-heap, then repeatedly move the max (root) to the end.
    static void heapSort(int[] a) {
        int n = a.length;
        for (int i = n / 2 - 1; i >= 0; i--) heapify(a, n, i);   // build heap: O(n)
        for (int end = n - 1; end > 0; end--) {
            swap(a, 0, end);            // largest goes to its final position
            heapify(a, end, 0);         // restore the heap on the rest
        }
    }

    // Sift node i down. Children of i are 2i+1 and 2i+2; heap size is n.
    static void heapify(int[] a, int n, int i) {
        while (true) {
            int largest = i, l = 2 * i + 1, r = 2 * i + 2;
            if (l < n && a[l] > a[largest]) largest = l;
            if (r < n && a[r] > a[largest]) largest = r;
            if (largest == i) return;
            swap(a, i, largest);
            i = largest;
        }
    }

    static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }

    public static void main(String[] args) {
        int[] a = {8, 3, 2, 7, 9, 1, 4};
        heapSort(a);
        System.out.println(Arrays.toString(a));
    }
}
```

**Output**

```text
[1, 2, 3, 4, 7, 8, 9]
```

**Time:** O(n log n) in every case. **Space:** O(1). **Stable:** no.

### Counting sort

Not comparison-based. **Count** how many times each value occurs, turn the counts into positions (a running total), then place each element directly. It works only for integers, or keys that map to integers, within a small range k.

**`CountingSort.java`**

```java
import java.util.Arrays;

public class CountingSort {
    // Count how often each value occurs, then rebuild the array. O(n + k)
    // k = max - min + 1, so use it only when the range of values is small.
    static int[] countingSort(int[] a) {
        if (a.length == 0) return a;
        int min = Arrays.stream(a).min().getAsInt();
        int max = Arrays.stream(a).max().getAsInt();
        int[] count = new int[max - min + 1];
        for (int x : a) count[x - min]++;                  // offset handles negatives

        for (int i = 1; i < count.length; i++) count[i] += count[i - 1]; // positions
        int[] out = new int[a.length];
        for (int i = a.length - 1; i >= 0; i--)            // backwards = stable
            out[--count[a[i] - min]] = a[i];
        return out;
    }

    public static void main(String[] args) {
        int[] a = {4, 2, 2, 8, 3, 3, 1, -1};
        System.out.println(Arrays.toString(countingSort(a)));
    }
}
```

**Output**

```text
[-1, 1, 2, 2, 3, 3, 4, 8]
```

**Time:** O(n + k). **Space:** O(n + k). **Stable:** yes (when filled backwards, as above). Use it when k isn't much larger than n, such as exam scores from 0 to 100.

### Radix sort

Sort integers **digit by digit**, from the least significant digit to the most significant, using a stable counting sort on each digit.

```text
[170, 45, 75, 90, 802, 24, 2, 66]
by 1s:    [170, 90, 802, 2, 24, 45, 75, 66]
by 10s:   [802, 2, 24, 45, 66, 170, 75, 90]
by 100s:  [2, 24, 45, 66, 75, 90, 170, 802]
```

**`RadixSort.java`**

```java
import java.util.Arrays;

public class RadixSort {
    // Sort by the 1s digit, then the 10s, then the 100s... (non-negative ints)
    // Each pass is a stable counting sort on one digit. O(d * (n + 10))
    static void radixSort(int[] a) {
        if (a.length == 0) return;
        int max = Arrays.stream(a).max().getAsInt();
        for (int exp = 1; max / exp > 0; exp *= 10) countByDigit(a, exp);
    }

    static void countByDigit(int[] a, int exp) {
        int[] out = new int[a.length];
        int[] count = new int[10];
        for (int x : a) count[(x / exp) % 10]++;
        for (int i = 1; i < 10; i++) count[i] += count[i - 1];
        for (int i = a.length - 1; i >= 0; i--) {
            int d = (a[i] / exp) % 10;
            out[--count[d]] = a[i];
        }
        System.arraycopy(out, 0, a, 0, a.length);
    }

    public static void main(String[] args) {
        int[] a = {170, 45, 75, 90, 802, 24, 2, 66};
        radixSort(a);
        System.out.println(Arrays.toString(a));
    }
}
```

**Output**

```text
[2, 24, 45, 66, 75, 90, 170, 802]
```

**Time:** O(d × (n + b)), where d is the number of digits and b the base (10). **Space:** O(n + b). **Stable:** yes. This version handles non-negative integers only.

### Comparing the sorts

| Algorithm | Best | Average | Worst | Extra space | Stable |
|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Counting | O(n + k) | O(n + k) | O(n + k) | O(n + k) | Yes |
| Radix | O(d(n + b)) | O(d(n + b)) | O(d(n + b)) | O(n + b) | Yes |

> 💡 **Interview note:** in real code, call `Arrays.sort(int[])` (a dual-pivot quick sort, O(n log n)) or `Collections.sort` / `list.sort` (Timsort, which is stable). Know merge sort and quick sort well enough to write them from memory, and be ready to explain why comparison sorts can't beat O(n log n).

## 4.5 Searching algorithms

### Linear search

Check each element in turn until you find the target or reach the end. It works on **any** array, sorted or not. **Time:** O(n). **Space:** O(1).

### Binary search

On a **sorted** array, compare the target with the middle element. If they match, you're done. If the target is larger, search the right half; if smaller, the left half. Each step halves the range. **Time:** O(log n). **Space:** O(1) iterative, O(log n) recursive.

```text
Find 21 in [1 3 5 7 9 11 13 15 17 19 21 23 25 27 29 31]
lo=0  hi=15  mid=7  -> 15 < 21, go right
lo=8  hi=15  mid=11 -> 23 > 21, go left
lo=8  hi=10  mid=9  -> 19 < 21, go right
lo=10 hi=10  mid=10 -> 21 found at index 10
```

### Jump search

On a **sorted** array, jump ahead in blocks of √n until you pass the target, then search that block linearly. **Time:** O(√n). **Space:** O(1). It sits between linear and binary search, and is useful when jumping back is expensive.

**`Searching.java`**

```java
public class Searching {

    // O(n): works on any array, sorted or not
    static int linearSearch(int[] a, int target) {
        for (int i = 0; i < a.length; i++)
            if (a[i] == target) return i;
        return -1;
    }

    // O(log n): sorted arrays only
    static int binarySearch(int[] a, int target) {
        int lo = 0, hi = a.length - 1;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (a[mid] == target) return mid;
            if (a[mid] < target) lo = mid + 1;
            else hi = mid - 1;
        }
        return -1;
    }

    // Same idea, written recursively (uses O(log n) stack space)
    static int binarySearchRec(int[] a, int target, int lo, int hi) {
        if (lo > hi) return -1;
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        return a[mid] < target ? binarySearchRec(a, target, mid + 1, hi)
                               : binarySearchRec(a, target, lo, mid - 1);
    }

    // O(sqrt n): jump ahead in blocks of sqrt(n), then scan one block. Sorted only.
    static int jumpSearch(int[] a, int target) {
        int n = a.length;
        if (n == 0) return -1;
        int step = (int) Math.sqrt(n);
        int prev = 0, next = step;
        while (next < n && a[next - 1] < target) {   // jump block by block
            prev = next;
            next += step;
        }
        for (int i = prev; i < Math.min(next, n); i++)   // linear scan in the block
            if (a[i] == target) return i;
        return -1;
    }

    public static void main(String[] args) {
        int[] a = {1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23, 25, 27, 29, 31};
        System.out.println("linear(21) = " + linearSearch(a, 21));
        System.out.println("binary(21) = " + binarySearch(a, 21));
        System.out.println("binaryRec(21) = " + binarySearchRec(a, 21, 0, a.length - 1));
        System.out.println("jump(21)   = " + jumpSearch(a, 21));
        System.out.println("jump(4)    = " + jumpSearch(a, 4));
    }
}
```

**Output**

```text
linear(21) = 10
binary(21) = 10
binaryRec(21) = 10
jump(21)   = 10
jump(4)    = -1
```

| Algorithm | Requires sorted data | Time | Space |
|---|---|---|---|
| Linear search | No | O(n) | O(1) |
| Binary search | Yes | O(log n) | O(1) |
| Jump search | Yes | O(√n) | O(1) |

> 💡 **Interview note:** write `mid = lo + (hi - lo) / 2` rather than `(lo + hi) / 2`, which can overflow for large indices. Binary search also applies to **answers**, not just arrays: if a condition is false up to some value and true after it, you can binary search for that point (for example, Koko Eating Bananas).

> ### ✅ Key takeaways
>
> - Algorithms must be precise, finite and feasible, with clear inputs and outputs. Plan with pseudocode or a flowchart before coding.
> - Analyze the best, average and worst cases. Amortized analysis averages occasional expensive steps over many cheap ones.
> - Divide and conquer splits a problem, solves the parts recursively and combines them: merge sort, quick sort, binary search.
> - Simple sorts (bubble, selection, insertion) are O(n²). Merge, quick and heap sort are O(n log n). Counting and radix sort avoid comparisons and run in linear time for small key ranges.
> - Linear search is O(n) on any data. Binary search is O(log n) and jump search O(√n), both on sorted data only.


---

# Appendix A: Big-O Cheat Sheet

| Data structure | Access | Search | Insert | Delete | Notes |
|---|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) | O(log n) search if sorted |
| ArrayList (dynamic array) | O(1) | O(n) | O(1)* at end, O(n) middle | O(1) at end, O(n) middle | * amortized |
| Singly linked list | O(n) | O(n) | O(1) at head | O(1) at head | O(1) at a known node |
| Doubly linked list | O(n) | O(n) | O(1) at either end | O(1) at either end | |
| Stack / queue / deque | top or front only | O(n) | O(1) | O(1) | `ArrayDeque` |
| Binary heap (PriorityQueue) | O(1) min or max | O(n) | O(log n) | O(log n) | Build from an array: O(n) |
| HashMap / HashSet | — | O(1) avg | O(1) avg | O(1) avg | No ordering |
| BST (unbalanced) | — | O(log n) avg, O(n) worst | same | same | |
| Balanced BST (AVL, TreeMap) | — | O(log n) | O(log n) | O(log n) | Sorted keys, floor and ceiling queries |
| Graph (adjacency list) | — | BFS/DFS O(V + E) | O(1) add edge | O(degree) | Space O(V + E) |

**Spotting the complexity from the code:**
- A single loop over the input is O(n). Two nested loops over it are O(n²).
- Halving the input each step (binary search, a balanced tree) is O(log n).
- Sorting first adds O(n log n). A loop with a hash map inside is O(n) on average.
- Recursion that branches twice per call and goes n levels deep is about O(2^n). Memoization often brings it down to O(n) or O(n²).


---

# Appendix B: Java Collections Cheat Sheet

| Need | Declaration | Key methods |
|---|---|---|
| Dynamic array | `List<Integer> list = new ArrayList<>();` | `add`, `get`, `set`, `remove`, `size`, `contains` |
| Fixed array | `int[] a = new int[n];` | `a.length`, `Arrays.sort`, `Arrays.fill`, `Arrays.toString` |
| 2D grid | `int[][] g = new int[r][c];` | `g[i][j]`, `Arrays.deepToString` |
| Stack | `Deque<Integer> st = new ArrayDeque<>();` | `push`, `pop`, `peek`, `isEmpty` |
| Queue | `Queue<Integer> q = new ArrayDeque<>();` | `offer`, `poll`, `peek` |
| Deque | `Deque<Integer> d = new ArrayDeque<>();` | `offerFirst/Last`, `pollFirst/Last` |
| Min-heap | `PriorityQueue<Integer> pq = new PriorityQueue<>();` | `offer`, `poll`, `peek` |
| Max-heap | `new PriorityQueue<>(Comparator.reverseOrder())` | same |
| Heap with custom order | `new PriorityQueue<int[]>((x, y) -> x[1] - y[1])` | sort by second value |
| Hash map | `Map<String, Integer> m = new HashMap<>();` | `put`, `get`, `getOrDefault`, `merge`, `computeIfAbsent` |
| Hash set | `Set<Integer> s = new HashSet<>();` | `add` (returns false if present), `contains`, `remove` |
| Sorted map | `TreeMap<Integer, String> tm = new TreeMap<>();` | `firstKey`, `floorKey`, `ceilingKey` |
| Graph | `List<List<Integer>> adj = new ArrayList<>();` | `adj.get(u).add(v)` |

**Common Java pitfalls:**
- `List<int>` doesn't compile. Use wrapper types: `List<Integer>`.
- Compare `Integer` objects with `.equals()`, not `==`. `==` only works by accident for values from -128 to 127.
- `list.remove(1)` removes **index 1**. To remove the value 1, use `list.remove(Integer.valueOf(1))`.
- `List.of(...)` and `.toList()` return immutable lists. Wrap them in `new ArrayList<>(...)` before changing them.
- Removing items from a list inside a for-each loop throws `ConcurrentModificationException`. Use `removeIf` or an `Iterator`.
- The comparator `(a, b) -> a - b` can overflow for large values. Use `Integer.compare(a, b)`.


---

# Appendix C: Corrections to the Original Slides

These are the changes made to the slide content while writing this guide, so you know where it differs from the course material.

| Slide | Original | Change |
|---|---|---|
| L1, p33 and p37 | "Linear time is efficient for sorting algorithms" and "Quadratic time is efficient for small datasets" | Removed. O(n) sorting needs special conditions (counting or radix sort). Quadratic algorithms are only *acceptable* for small inputs. |
| L1, p32 | The "addition of two elements" example showed unrelated stack code | Replaced with correct O(1) examples |
| L1, p12 | `boolean` described as 1 byte | In Java, a boolean's size depends on the JVM; only true and false are defined |
| L1, p36 | JavaScript `Math.floor((low + high) / 2)` | Java `lo + (hi - lo) / 2`, which avoids integer overflow |
| L2, p16-17 | Unrelated Python factorial code appeared next to the 2D array examples | Removed |
| L2, p28 | Linked list insertion and deletion are "O(1)" | O(1) only once you hold the node. Finding position i costs O(i) |
| L2, p42 | `insertAtPosition(..., 1)` inserted after the head instead of making a new head; the caption said "at the end" | Position 1 handled correctly; bounds checked; caption fixed |
| L2, p56-57 | The linked-list stack's `pop()` never decreased `size`, and `peek()` returned nothing | Both fixed |
| L2, p67 | Array queue used `shift()`, which is O(n) per dequeue | Replaced with a circular array, O(1) per dequeue |
| L2, p62 | Lists `isNull()` | The standard name is `isEmpty()` |
| L3, p30-31 | The in-order and post-order sequences printed for the example tree were wrong | Corrected: in-order `A B C D E F G H I`, post-order `A C E D B H I G F` |
| L3, p52 | Simple graph: "each pair connected by **exactly** one edge" | **At most** one edge and no self-loops ("exactly one" describes a complete graph) |
| L3, p62 | Disconnected graph: "no edges connecting its vertices... a null graph" | A disconnected graph has at least one pair of vertices with no path between them. A null graph is only the extreme case with no edges at all |
| L3, p83 | DFS: "using the **FIFO** principle, pop the topmost element" | DFS uses **LIFO** (a stack). FIFO is BFS |
| All lessons | JavaScript code (`let`, `console.log`, `Map`, `push`/`shift`) | Rewritten in Java, compiled and tested |
