# Data Structures & Algorithms with Python: From Basics to Advanced

## Preface
This book is a practical, example-driven guide to data structures and algorithms (DSA) using Python. Each page is concise and focused, building from fundamentals to advanced techniques with real-time examples.

---

### Page 1: What Are Data Structures?
Data structures organize information so we can store, retrieve, and update it efficiently. A list of contacts could be stored in an array, but searching becomes slow as the list grows. A better structure like a hash table can provide fast lookups. Choosing the right structure is a core engineering skill.

### Page 2: What Are Algorithms?
An algorithm is a step-by-step procedure to solve a problem. We measure algorithms by correctness and efficiency. Efficiency usually means time complexity (how fast) and space complexity (how much memory). The same task can be done by multiple algorithms, each with trade-offs.

### Page 3: Big-O Notation
Big-O gives a high-level measure of how runtime grows with input size. Examples: O(1) constant time, O(log n) logarithmic, O(n) linear, O(n log n) quasi-linear, O(n^2) quadratic. You use Big-O to compare algorithms regardless of hardware.

### Page 4: Python Basics for DSA
Python’s built-ins (list, dict, set) are powerful for DSA. Lists are dynamic arrays, dicts are hash tables, sets are hash sets. Understanding their performance is critical for algorithmic thinking.

### Page 5: A First Example (Linear Search)
Find an element in a list by scanning each item.

```python
def linear_search(arr, target):
    for i, value in enumerate(arr):
        if value == target:
            return i
    return -1
```

Time: O(n), Space: O(1).

### Page 6: Problem Solving Workflow
1) Clarify the input/output. 2) Test small examples. 3) Identify constraints. 4) Choose a data structure. 5) Design algorithm. 6) Analyze complexity. 7) Implement cleanly.

---

## Arrays and Strings

### Page 7: Arrays (Lists in Python)
Python lists store elements contiguously. Indexing is O(1), but inserting in the middle is O(n) due to shifting.

### Page 8: Reversing a List
```python
def reverse_list(arr):
    return arr[::-1]
```
Slicing is concise but creates a new list. In-place reverse is `arr.reverse()`.

### Page 9: Two-Pointer Technique
Useful for arrays/strings: start from both ends, move inward based on conditions. Example: check if a string is a palindrome.

```python
def is_palindrome(s):
    i, j = 0, len(s) - 1
    while i < j:
        if s[i] != s[j]:
            return False
        i += 1
        j -= 1
    return True
```

### Page 10: Sliding Window
For subarray problems, use a moving window to keep O(n) time. Example: max sum of size k.

```python
def max_sum_k(arr, k):
    window_sum = sum(arr[:k])
    max_sum = window_sum
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]
        max_sum = max(max_sum, window_sum)
    return max_sum
```

### Page 11: Prefix Sums
Prefix sums store cumulative totals for quick range sum queries.

```python
def build_prefix(arr):
    prefix = [0]
    for x in arr:
        prefix.append(prefix[-1] + x)
    return prefix

def range_sum(prefix, l, r):
    return prefix[r + 1] - prefix[l]
```

### Page 12: String Basics
Strings are immutable in Python. Building strings in loops should use lists + `''.join()` to avoid O(n^2).

### Page 13: Counting Characters
```python
from collections import Counter

def most_common_char(s):
    counts = Counter(s)
    return counts.most_common(1)[0]
```

### Page 14: Real-Time Example (Log Parser)
When scanning log lines, use a sliding window or prefix sums to compute metrics over time. Efficient parsing prevents slow, repeated scans.

---

## Linked Lists

### Page 15: Singly Linked List
Nodes contain a value and reference to next. Insert at head is O(1), search is O(n).

```python
class Node:
    def __init__(self, value, next=None):
        self.value = value
        self.next = next
```

### Page 16: Traversal
```python
def print_list(head):
    curr = head
    while curr:
        print(curr.value)
        curr = curr.next
```

### Page 17: Reverse Linked List
```python
def reverse(head):
    prev, curr = None, head
    while curr:
        nxt = curr.next
        curr.next = prev
        prev = curr
        curr = nxt
    return prev
```

### Page 18: Cycle Detection (Floyd’s)
Use slow/fast pointers to detect cycles in O(n) time and O(1) space.

```python
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
```

### Page 19: Real-Time Example (Browser History)
A doubly linked list helps navigate back/forward efficiently in a browser history model.

---

## Stacks and Queues

### Page 20: Stack Basics
A stack is LIFO. Python list supports `append` and `pop` in O(1).

```python
stack = []
stack.append(10)
stack.append(20)
stack.pop()
```

### Page 21: Valid Parentheses
```python
def is_valid(s):
    pairs = {')': '(', ']': '[', '}': '{'}
    stack = []
    for ch in s:
        if ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False
        else:
            stack.append(ch)
    return not stack
```

### Page 22: Queue Basics
A queue is FIFO. Use `collections.deque` for O(1) enqueue/dequeue.

```python
from collections import deque

q = deque([1, 2, 3])
q.append(4)
q.popleft()
```

### Page 23: Monotonic Stack
Used to find next greater element efficiently. Maintain stack in decreasing order.

### Page 24: Real-Time Example (Job Scheduling)
Queues model background jobs in a web service. Deque keeps throughput stable.

---

## Hash Tables and Sets

### Page 25: Hash Tables
Python dict provides average O(1) inserts/lookup. Key collisions are handled internally.

### Page 26: Frequency Counting
```python
def can_anagram(a, b):
    if len(a) != len(b):
        return False
    from collections import Counter
    return Counter(a) == Counter(b)
```

### Page 27: Hash Set Use
Sets remove duplicates and test membership quickly.

```python
def contains_duplicates(nums):
    return len(nums) != len(set(nums))
```

### Page 28: Two-Sum Problem
```python
def two_sum(nums, target):
    seen = {}
    for i, n in enumerate(nums):
        if target - n in seen:
            return [seen[target - n], i]
        seen[n] = i
    return []
```

### Page 29: Real-Time Example (Caching)
LRU cache uses hash table + linked list. Hash table maps keys to nodes, linked list keeps order.

---

## Recursion and Backtracking

### Page 30: Recursion Basics
Recursion solves problems by reducing to smaller subproblems. Always define base case.

```python
def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)
```

### Page 31: Fibonacci (Memoization)
```python
def fib(n, memo=None):
    if memo is None:
        memo = {}
    if n in memo:
        return memo[n]
    if n <= 1:
        return n
    memo[n] = fib(n - 1, memo) + fib(n - 2, memo)
    return memo[n]
```

### Page 32: Backtracking Template
```python
def backtrack(path, options):
    if is_goal(path):
        record(path)
        return
    for choice in options:
        if valid(choice, path):
            path.append(choice)
            backtrack(path, next_options(choice))
            path.pop()
```

### Page 33: Real-Time Example (Sudoku)
Backtracking fills empty cells and undoes choices when constraints break.

---

## Trees

### Page 34: Tree Terminology
Root, child, leaf, height, depth. Binary tree has up to two children per node.

### Page 35: Binary Tree Node
```python
class TreeNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

### Page 36: Tree Traversals
Preorder, inorder, postorder are DFS. Level-order is BFS.

```python
def inorder(root):
    if not root:
        return []
    return inorder(root.left) + [root.val] + inorder(root.right)
```

### Page 37: BFS with Queue
```python
from collections import deque

def level_order(root):
    if not root:
        return []
    result, q = [], deque([root])
    while q:
        node = q.popleft()
        result.append(node.val)
        if node.left:
            q.append(node.left)
        if node.right:
            q.append(node.right)
    return result
```

### Page 38: Binary Search Tree
Left subtree smaller, right subtree larger. Search, insert, delete in average O(log n).

### Page 39: Real-Time Example (Autocomplete)
Tries (prefix trees) store words for fast prefix search used in autocomplete.

---

## Heaps and Priority Queues

### Page 40: Heap Basics
Heap maintains a partial order where root is min or max. Python `heapq` is min-heap.

```python
import heapq

nums = [5, 1, 9]
heapq.heapify(nums)
heapq.heappush(nums, 2)
heapq.heappop(nums)
```

### Page 41: Top-K Elements
Use a heap to keep top-k largest in O(n log k).

### Page 42: Real-Time Example (Task Scheduling)
Priority queues schedule tasks by urgency in systems and OS design.

---

## Graphs

### Page 43: Graph Representations
Adjacency list is space efficient; adjacency matrix is fast for dense graphs.

```python
graph = {
    'A': ['B', 'C'],
    'B': ['D'],
    'C': ['D'],
    'D': []
}
```

### Page 44: DFS
```python
def dfs(node, graph, visited):
    if node in visited:
        return
    visited.add(node)
    for nei in graph[node]:
        dfs(nei, graph, visited)
```

### Page 45: BFS Shortest Path (Unweighted)
```python
from collections import deque

def shortest_path(graph, start, target):
    q = deque([(start, 0)])
    visited = {start}
    while q:
        node, dist = q.popleft()
        if node == target:
            return dist
        for nei in graph[node]:
            if nei not in visited:
                visited.add(nei)
                q.append((nei, dist + 1))
    return -1
```

### Page 46: Dijkstra’s Algorithm
Weighted shortest path with non-negative weights using priority queue.

### Page 47: Real-Time Example (Maps Routing)
Navigation apps use Dijkstra or A* to compute shortest routes.

---

## Sorting and Searching

### Page 48: Bubble Sort (Educational)
```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
    return arr
```

### Page 49: Merge Sort
```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    return result + left[i:] + right[j:]
```

### Page 50: Quick Sort
```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr)//2]
    left = [x for x in arr if x < pivot]
    mid = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quick_sort(left) + mid + quick_sort(right)
```

### Page 51: Binary Search
```python
def binary_search(arr, target):
    low, high = 0, len(arr) - 1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            return mid
        if arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1
```

### Page 52: Real-Time Example (Search Suggest)
Binary search in sorted arrays supports fast lookup for autocomplete suggestions.

---

## Dynamic Programming

### Page 53: DP Idea
Store solutions to subproblems to avoid recomputation. Use memoization or tabulation.

### Page 54: Climbing Stairs
```python
def climb_stairs(n):
    if n <= 2:
        return n
    a, b = 1, 2
    for _ in range(3, n + 1):
        a, b = b, a + b
    return b
```

### Page 55: Knapsack (0/1)
```python
def knapsack(weights, values, capacity):
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        for w in range(capacity + 1):
            if weights[i - 1] <= w:
                dp[i][w] = max(dp[i - 1][w], values[i - 1] + dp[i - 1][w - weights[i - 1]])
            else:
                dp[i][w] = dp[i - 1][w]
    return dp[n][capacity]
```

### Page 56: Real-Time Example (Budget Planning)
Knapsack models selecting projects under budget with maximum return.

---

## Advanced Topics

### Page 57: Union-Find (Disjoint Set)
```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False
        if self.rank[ra] < self.rank[rb]:
            self.parent[ra] = rb
        elif self.rank[ra] > self.rank[rb]:
            self.parent[rb] = ra
        else:
            self.parent[rb] = ra
            self.rank[ra] += 1
        return True
```

### Page 58: Bit Manipulation
Use bit masks for fast set membership and toggling.

```python
def is_bit_set(x, k):
    return (x & (1 << k)) != 0
```

### Page 59: Greedy Algorithms
Greedy picks locally optimal choices. Example: activity selection.

```python
def select_activities(activities):
    activities.sort(key=lambda x: x[1])
    result = []
    end = -1
    for start, finish in activities:
        if start >= end:
            result.append((start, finish))
            end = finish
    return result
```

### Page 60: Real-Time Example (Compression)
Huffman coding uses greedy selection to minimize encoding length.

---

## Final Notes
Practice is key. Solve problems in platforms like LeetCode or HackerRank, analyze alternative solutions, and always revisit complexity analysis. This book provides the foundation—your problem-solving journey builds mastery.

