# Data Structures and Algorithms
## A Complete Guide from Basics to Advanced with Python

---

## Table of Contents

1. [Introduction to DSA](#chapter-1-introduction-to-dsa)
2. [Python Fundamentals for DSA](#chapter-2-python-fundamentals-for-dsa)
3. [Arrays and Lists](#chapter-3-arrays-and-lists)
4. [Stacks and Queues](#chapter-4-stacks-and-queues)
5. [Linked Lists](#chapter-5-linked-lists)
6. [Trees](#chapter-6-trees)
7. [Graphs](#chapter-7-graphs)
8. [Hashing](#chapter-8-hashing)
9. [Sorting Algorithms](#chapter-9-sorting-algorithms)
10. [Searching Algorithms](#chapter-10-searching-algorithms)
11. [Dynamic Programming](#chapter-11-dynamic-programming)
12. [Advanced Topics](#chapter-12-advanced-topics)

---

# Chapter 1: Introduction to DSA

## What are Data Structures?

Data structures are specialized formats for organizing, processing, retrieving, and storing data. They enable efficient access and modification of data based on specific requirements.

## What are Algorithms?

Algorithms are step-by-step procedures or formulas for solving problems. They transform input data into desired output through a finite sequence of operations.

## Why Study DSA?

1. **Problem-Solving Skills**: DSA enhances logical thinking and problem decomposition
2. **Efficient Solutions**: Choose the right data structure for optimal performance
3. **Interview Preparation**: Essential for technical interviews at major tech companies
4. **Software Development**: Foundation for building scalable applications

## Time and Space Complexity

### Big O Notation

Big O notation describes the upper bound of time or space complexity:

- **O(1)**: Constant time - single operation regardless of input size
- **O(log n)**: Logarithmic - halving the problem space each iteration
- **O(n)**: Linear - proportional to input size
- **O(n log n)**: Linearithmic - efficient sorting algorithms
- **O(n²)**: Quadratic - nested loops
- **O(2ⁿ)**: Exponential - recursive solutions with branching

### Real-Time Example: Social Media Feed

```python
# O(1) - Getting user profile by ID
def get_user_profile(user_id):
    return database[user_id]  # Direct hash table lookup

# O(n) - Displaying all posts in feed
def display_feed(posts):
    for post in posts:  # Iterate through all posts
        render_post(post)

# O(n²) - Finding mutual friends (naive approach)
def find_mutual_friends(user1_friends, user2_friends):
    mutual = []
    for friend1 in user1_friends:
        for friend2 in user2_friends:
            if friend1 == friend2:
                mutual.append(friend1)
    return mutual
```

---

# Chapter 2: Python Fundamentals for DSA

## Essential Python Concepts

### Lists and List Comprehensions

```python
# Basic list operations
numbers = [1, 2, 3, 4, 5]
numbers.append(6)        # O(1) average
numbers.insert(0, 0)     # O(n) - shifts all elements
numbers.pop()            # O(1) from end
numbers.pop(0)           # O(n) from beginning

# List comprehension
squares = [x**2 for x in range(10)]
evens = [x for x in range(20) if x % 2 == 0]
```

### Dictionaries (Hash Maps)

```python
# Student grade management system
student_grades = {}

# Add student - O(1)
student_grades['Alice'] = 95
student_grades['Bob'] = 87

# Retrieve grade - O(1)
print(student_grades.get('Alice', 'Not Found'))

# Check existence - O(1)
if 'Charlie' in student_grades:
    print(f"Grade: {student_grades['Charlie']}")
```

### Sets

```python
# Unique visitor tracking
visitors_today = {'user123', 'user456', 'user789'}
visitors_yesterday = {'user456', 'user999', 'user111'}

# Union - all unique visitors
all_visitors = visitors_today | visitors_yesterday

# Intersection - returning visitors
returning = visitors_today & visitors_yesterday

# Difference - new visitors today
new_today = visitors_today - visitors_yesterday
```

### Tuples and Named Tuples

```python
from collections import namedtuple

# Immutable coordinate
point = (10, 20)
x, y = point

# More readable with namedtuple
Point = namedtuple('Point', ['x', 'y'])
p = Point(10, 20)
print(f"X: {p.x}, Y: {p.y}")
```

---

# Chapter 3: Arrays and Lists

## Understanding Arrays in Python

Python lists are dynamic arrays that can grow or shrink in size. They store elements in contiguous memory locations.

### Real-Time Example: E-commerce Shopping Cart

```python
class ShoppingCart:
    def __init__(self):
        self.items = []

    def add_item(self, product, quantity, price):
        """Add item to cart - O(1)"""
        self.items.append({
            'product': product,
            'quantity': quantity,
            'price': price
        })

    def remove_item(self, product):
        """Remove item by product name - O(n)"""
        for i, item in enumerate(self.items):
            if item['product'] == product:
                self.items.pop(i)
                return True
        return False

    def calculate_total(self):
        """Calculate total price - O(n)"""
        return sum(item['quantity'] * item['price'] for item in self.items)

    def apply_discount(self, percentage):
        """Apply discount to all items - O(n)"""
        for item in self.items:
            item['price'] *= (1 - percentage / 100)

# Usage
cart = ShoppingCart()
cart.add_item('Laptop', 1, 1200)
cart.add_item('Mouse', 2, 25)
cart.add_item('Keyboard', 1, 75)
print(f"Total: ${cart.calculate_total()}")
cart.apply_discount(10)
print(f"After 10% discount: ${cart.calculate_total()}")
```

## Two Pointer Technique

```python
def remove_duplicates(arr):
    """Remove duplicates from sorted array - O(n)

    Real-time: Clean up sorted log entries
    """
    if not arr:
        return 0

    write_pointer = 1

    for read_pointer in range(1, len(arr)):
        if arr[read_pointer] != arr[read_pointer - 1]:
            arr[write_pointer] = arr[read_pointer]
            write_pointer += 1

    return write_pointer

# Example: Server logs with timestamps
logs = [100, 100, 200, 200, 300, 400, 400, 500]
unique_count = remove_duplicates(logs)
print(f"Unique log entries: {logs[:unique_count]}")
```

## Sliding Window Technique

```python
def max_sum_subarray(arr, k):
    """Find maximum sum of k consecutive elements - O(n)

    Real-time: Find best k-day revenue period
    """
    if len(arr) < k:
        return None

    # Calculate sum of first window
    window_sum = sum(arr[:k])
    max_sum = window_sum

    # Slide the window
    for i in range(k, len(arr)):
        window_sum = window_sum - arr[i - k] + arr[i]
        max_sum = max(max_sum, window_sum)

    return max_sum

# Example: Daily revenue for past 30 days
daily_revenue = [1500, 2000, 1800, 2200, 2500, 2100, 1900, 2300, 2400, 2600]
best_3_days = max_sum_subarray(daily_revenue, 3)
print(f"Best 3-day revenue: ${best_3_days}")
```

## Kadane's Algorithm (Maximum Subarray)

```python
def max_subarray_sum(arr):
    """Find maximum sum of contiguous subarray - O(n)

    Real-time: Find period of maximum profit
    """
    max_current = max_global = arr[0]
    start = end = temp_start = 0

    for i in range(1, len(arr)):
        if arr[i] > max_current + arr[i]:
            max_current = arr[i]
            temp_start = i
        else:
            max_current = max_current + arr[i]

        if max_current > max_global:
            max_global = max_current
            start = temp_start
            end = i

    return max_global, start, end

# Example: Daily profit/loss
daily_profit = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
max_profit, start_day, end_day = max_subarray_sum(daily_profit)
print(f"Maximum profit: ${max_profit} from day {start_day} to {end_day}")
```

---

# Chapter 4: Stacks and Queues

## Stack: Last-In-First-Out (LIFO)

A stack is a linear data structure that follows the LIFO principle. Think of it like a stack of plates.

### Real-Time Example: Browser History

```python
class BrowserHistory:
    def __init__(self, homepage):
        self.history = [homepage]
        self.current = 0

    def visit(self, url):
        """Visit new URL - O(1)"""
        # Remove forward history
        self.history = self.history[:self.current + 1]
        self.history.append(url)
        self.current += 1

    def back(self, steps):
        """Go back in history - O(1)"""
        self.current = max(0, self.current - steps)
        return self.history[self.current]

    def forward(self, steps):
        """Go forward in history - O(1)"""
        self.current = min(len(self.history) - 1, self.current + steps)
        return self.history[self.current]

# Usage
browser = BrowserHistory("google.com")
browser.visit("youtube.com")
browser.visit("facebook.com")
print(browser.back(1))      # youtube.com
print(browser.forward(1))   # facebook.com
```

### Balanced Parentheses Checker

```python
def is_balanced(expression):
    """Check if parentheses are balanced - O(n)

    Real-time: Validate code syntax
    """
    stack = []
    matching = {'(': ')', '[': ']', '{': '}'}

    for char in expression:
        if char in matching:
            stack.append(char)
        elif char in matching.values():
            if not stack or matching[stack.pop()] != char:
                return False

    return len(stack) == 0

# Examples
print(is_balanced("{[()]}"))      # True
print(is_balanced("{[(])}"))      # False
print(is_balanced("((()))"))      # True
```

### Postfix Expression Evaluation

```python
def evaluate_postfix(expression):
    """Evaluate postfix expression - O(n)

    Real-time: Calculator implementation
    """
    stack = []
    operators = {'+', '-', '*', '/'}

    for token in expression.split():
        if token not in operators:
            stack.append(int(token))
        else:
            b = stack.pop()
            a = stack.pop()

            if token == '+':
                stack.append(a + b)
            elif token == '-':
                stack.append(a - b)
            elif token == '*':
                stack.append(a * b)
            elif token == '/':
                stack.append(a // b)

    return stack[0]

# Example: "5 3 + 2 *" means (5 + 3) * 2
result = evaluate_postfix("5 3 + 2 *")
print(f"Result: {result}")  # 16
```

## Queue: First-In-First-Out (FIFO)

### Real-Time Example: Customer Service System

```python
from collections import deque

class CustomerServiceQueue:
    def __init__(self):
        self.queue = deque()
        self.ticket_number = 0

    def add_customer(self, name, issue):
        """Add customer to queue - O(1)"""
        self.ticket_number += 1
        customer = {
            'ticket': self.ticket_number,
            'name': name,
            'issue': issue
        }
        self.queue.append(customer)
        return self.ticket_number

    def serve_next(self):
        """Serve next customer - O(1)"""
        if self.queue:
            return self.queue.popleft()
        return None

    def peek_next(self):
        """See next customer without removing - O(1)"""
        if self.queue:
            return self.queue[0]
        return None

    def get_queue_size(self):
        """Get number of waiting customers - O(1)"""
        return len(self.queue)

# Usage
service = CustomerServiceQueue()
service.add_customer("Alice", "Password reset")
service.add_customer("Bob", "Billing inquiry")
service.add_customer("Charlie", "Technical support")

print(f"Queue size: {service.get_queue_size()}")
print(f"Now serving: {service.serve_next()}")
print(f"Next up: {service.peek_next()}")
```

### Circular Queue (Ring Buffer)

```python
class CircularQueue:
    """Fixed-size queue for streaming data

    Real-time: Network packet buffer
    """
    def __init__(self, capacity):
        self.capacity = capacity
        self.queue = [None] * capacity
        self.front = 0
        self.rear = -1
        self.size = 0

    def enqueue(self, item):
        """Add item - O(1)"""
        if self.size == self.capacity:
            return False  # Queue full

        self.rear = (self.rear + 1) % self.capacity
        self.queue[self.rear] = item
        self.size += 1
        return True

    def dequeue(self):
        """Remove item - O(1)"""
        if self.size == 0:
            return None  # Queue empty

        item = self.queue[self.front]
        self.front = (self.front + 1) % self.capacity
        self.size -= 1
        return item

    def is_full(self):
        return self.size == self.capacity

    def is_empty(self):
        return self.size == 0

# Usage: Network packet buffer
buffer = CircularQueue(5)
for i in range(7):
    success = buffer.enqueue(f"Packet {i}")
    if not success:
        print(f"Buffer full, dropping Packet {i}")
```

---

# Chapter 5: Linked Lists

## Understanding Linked Lists

A linked list is a linear data structure where elements are stored in nodes. Each node contains data and a reference (link) to the next node.

### Node Structure

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedList:
    def __init__(self):
        self.head = None

    def append(self, data):
        """Add node at the end - O(n)"""
        new_node = Node(data)

        if not self.head:
            self.head = new_node
            return

        current = self.head
        while current.next:
            current = current.next
        current.next = new_node

    def prepend(self, data):
        """Add node at the beginning - O(1)"""
        new_node = Node(data)
        new_node.next = self.head
        self.head = new_node

    def delete(self, data):
        """Delete first occurrence - O(n)"""
        if not self.head:
            return

        if self.head.data == data:
            self.head = self.head.next
            return

        current = self.head
        while current.next:
            if current.next.data == data:
                current.next = current.next.next
                return
            current = current.next

    def display(self):
        """Print all nodes - O(n)"""
        elements = []
        current = self.head
        while current:
            elements.append(str(current.data))
            current = current.next
        return " -> ".join(elements)
```

### Real-Time Example: Music Playlist

```python
class Song:
    def __init__(self, title, artist, duration):
        self.title = title
        self.artist = artist
        self.duration = duration
        self.next = None

class Playlist:
    def __init__(self, name):
        self.name = name
        self.head = None
        self.current = None

    def add_song(self, title, artist, duration):
        """Add song to playlist - O(n)"""
        new_song = Song(title, artist, duration)

        if not self.head:
            self.head = new_song
            self.current = new_song
            return

        current = self.head
        while current.next:
            current = current.next
        current.next = new_song

    def play_next(self):
        """Play next song - O(1)"""
        if self.current and self.current.next:
            self.current = self.current.next
            return f"Now playing: {self.current.title} by {self.current.artist}"
        return "End of playlist"

    def remove_song(self, title):
        """Remove song from playlist - O(n)"""
        if not self.head:
            return False

        if self.head.title == title:
            self.head = self.head.next
            return True

        current = self.head
        while current.next:
            if current.next.title == title:
                current.next = current.next.next
                return True
            current = current.next
        return False

    def get_total_duration(self):
        """Calculate total playlist duration - O(n)"""
        total = 0
        current = self.head
        while current:
            total += current.duration
            current = current.next
        return total

# Usage
my_playlist = Playlist("Favorites")
my_playlist.add_song("Bohemian Rhapsody", "Queen", 354)
my_playlist.add_song("Stairway to Heaven", "Led Zeppelin", 482)
my_playlist.add_song("Hotel California", "Eagles", 391)

print(f"Total duration: {my_playlist.get_total_duration()} seconds")
print(my_playlist.play_next())
```

## Doubly Linked List

```python
class DNode:
    def __init__(self, data):
        self.data = data
        self.prev = None
        self.next = None

class DoublyLinkedList:
    def __init__(self):
        self.head = None
        self.tail = None

    def append(self, data):
        """Add node at end - O(1) with tail pointer"""
        new_node = DNode(data)

        if not self.head:
            self.head = self.tail = new_node
            return

        new_node.prev = self.tail
        self.tail.next = new_node
        self.tail = new_node

    def delete(self, data):
        """Delete node - O(n)"""
        current = self.head

        while current:
            if current.data == data:
                if current.prev:
                    current.prev.next = current.next
                else:
                    self.head = current.next

                if current.next:
                    current.next.prev = current.prev
                else:
                    self.tail = current.prev
                return True
            current = current.next
        return False

# Real-time: Browser tabs with forward/backward navigation
class BrowserTabs:
    def __init__(self):
        self.tabs = DoublyLinkedList()
        self.current_tab = None

    def open_tab(self, url):
        self.tabs.append(url)
        if not self.current_tab:
            self.current_tab = self.tabs.head
```

## Reverse a Linked List

```python
def reverse_linked_list(head):
    """Reverse linked list - O(n)

    Real-time: Undo operation implementation
    """
    prev = None
    current = head

    while current:
        next_node = current.next
        current.next = prev
        prev = current
        current = next_node

    return prev
```

## Detect Cycle (Floyd's Algorithm)

```python
def has_cycle(head):
    """Detect cycle in linked list - O(n)

    Real-time: Detect infinite loops in workflows
    """
    if not head:
        return False

    slow = fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

        if slow == fast:
            return True

    return False
```

---

# Chapter 6: Trees

## Binary Trees

A tree is a hierarchical data structure with a root node and child nodes forming a parent-child relationship.

### Basic Binary Tree Structure

```python
class TreeNode:
    def __init__(self, value):
        self.value = value
        self.left = None
        self.right = None

class BinaryTree:
    def __init__(self):
        self.root = None

    def insert(self, value):
        """Insert value into tree"""
        if not self.root:
            self.root = TreeNode(value)
        else:
            self._insert_recursive(self.root, value)

    def _insert_recursive(self, node, value):
        """Helper method for insertion"""
        if value < node.value:
            if node.left is None:
                node.left = TreeNode(value)
            else:
                self._insert_recursive(node.left, value)
        else:
            if node.right is None:
                node.right = TreeNode(value)
            else:
                self._insert_recursive(node.right, value)
```

## Tree Traversals

```python
class TreeTraversal:
    def inorder(self, root):
        """Left -> Root -> Right - O(n)

        Real-time: Print sorted values from BST
        """
        result = []
        if root:
            result.extend(self.inorder(root.left))
            result.append(root.value)
            result.extend(self.inorder(root.right))
        return result

    def preorder(self, root):
        """Root -> Left -> Right - O(n)

        Real-time: Copy tree structure
        """
        result = []
        if root:
            result.append(root.value)
            result.extend(self.preorder(root.left))
            result.extend(self.preorder(root.right))
        return result

    def postorder(self, root):
        """Left -> Right -> Root - O(n)

        Real-time: Delete tree nodes, calculate directory size
        """
        result = []
        if root:
            result.extend(self.postorder(root.left))
            result.extend(self.postorder(root.right))
            result.append(root.value)
        return result

    def level_order(self, root):
        """Breadth-First Search - O(n)

        Real-time: Level-by-level processing
        """
        if not root:
            return []

        result = []
        queue = [root]

        while queue:
            level_size = len(queue)
            level = []

            for _ in range(level_size):
                node = queue.pop(0)
                level.append(node.value)

                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)

            result.append(level)

        return result
```

### Real-Time Example: File System Hierarchy

```python
class FileNode:
    def __init__(self, name, is_file=False, size=0):
        self.name = name
        self.is_file = is_file
        self.size = size
        self.children = []

    def add_child(self, child):
        """Add file or folder"""
        self.children.append(child)

    def get_total_size(self):
        """Calculate total size recursively - O(n)"""
        if self.is_file:
            return self.size

        total = 0
        for child in self.children:
            total += child.get_total_size()
        return total

    def find_file(self, filename):
        """Search for file - O(n)"""
        if self.name == filename:
            return self

        if not self.is_file:
            for child in self.children:
                result = child.find_file(filename)
                if result:
                    return result
        return None

    def print_structure(self, indent=0):
        """Display directory structure"""
        prefix = "  " * indent
        file_type = "FILE" if self.is_file else "DIR"
        print(f"{prefix}{self.name} ({file_type})")

        for child in self.children:
            child.print_structure(indent + 1)

# Usage: Building a file system
root = FileNode("/", is_file=False)
documents = FileNode("Documents", is_file=False)
downloads = FileNode("Downloads", is_file=False)

documents.add_child(FileNode("resume.pdf", is_file=True, size=524288))
documents.add_child(FileNode("cover_letter.docx", is_file=True, size=102400))
downloads.add_child(FileNode("installer.exe", is_file=True, size=10485760))

root.add_child(documents)
root.add_child(downloads)

root.print_structure()
print(f"Total size: {root.get_total_size()} bytes")
```

## Binary Search Tree (BST)

```python
class BST:
    def __init__(self):
        self.root = None

    def insert(self, value):
        """Insert value maintaining BST property - O(log n) average"""
        self.root = self._insert_recursive(self.root, value)

    def _insert_recursive(self, node, value):
        if not node:
            return TreeNode(value)

        if value < node.value:
            node.left = self._insert_recursive(node.left, value)
        elif value > node.value:
            node.right = self._insert_recursive(node.right, value)

        return node

    def search(self, value):
        """Search for value - O(log n) average"""
        return self._search_recursive(self.root, value)

    def _search_recursive(self, node, value):
        if not node or node.value == value:
            return node

        if value < node.value:
            return self._search_recursive(node.left, value)
        return self._search_recursive(node.right, value)

    def find_min(self, node):
        """Find minimum value - O(log n)"""
        while node.left:
            node = node.left
        return node

    def delete(self, value):
        """Delete value - O(log n) average"""
        self.root = self._delete_recursive(self.root, value)

    def _delete_recursive(self, node, value):
        if not node:
            return node

        if value < node.value:
            node.left = self._delete_recursive(node.left, value)
        elif value > node.value:
            node.right = self._delete_recursive(node.right, value)
        else:
            # Node with one or no child
            if not node.left:
                return node.right
            elif not node.right:
                return node.left

            # Node with two children
            min_larger = self.find_min(node.right)
            node.value = min_larger.value
            node.right = self._delete_recursive(node.right, min_larger.value)

        return node

# Real-time: Employee database sorted by ID
employee_db = BST()
employee_db.insert(1005)
employee_db.insert(1002)
employee_db.insert(1008)
employee_db.insert(1001)

result = employee_db.search(1002)
print(f"Employee found: {result is not None}")
```

---

# Chapter 7: Graphs

## Graph Representation

Graphs consist of vertices (nodes) and edges (connections). They can be directed or undirected, weighted or unweighted.

### Adjacency List Representation

```python
class Graph:
    def __init__(self, directed=False):
        self.graph = {}
        self.directed = directed

    def add_vertex(self, vertex):
        """Add vertex - O(1)"""
        if vertex not in self.graph:
            self.graph[vertex] = []

    def add_edge(self, u, v, weight=1):
        """Add edge - O(1)"""
        if u not in self.graph:
            self.add_vertex(u)
        if v not in self.graph:
            self.add_vertex(v)

        self.graph[u].append((v, weight))

        if not self.directed:
            self.graph[v].append((u, weight))

    def get_neighbors(self, vertex):
        """Get adjacent vertices - O(1)"""
        return self.graph.get(vertex, [])

    def display(self):
        """Display graph structure"""
        for vertex in self.graph:
            neighbors = [f"{v}({w})" for v, w in self.graph[vertex]]
            print(f"{vertex}: {', '.join(neighbors)}")
```

### Real-Time Example: Social Network

```python
class SocialNetwork:
    def __init__(self):
        self.network = {}

    def add_user(self, user_id):
        """Add new user - O(1)"""
        if user_id not in self.network:
            self.network[user_id] = []

    def add_friendship(self, user1, user2):
        """Create bidirectional friendship - O(1)"""
        if user1 not in self.network:
            self.add_user(user1)
        if user2 not in self.network:
            self.add_user(user2)

        self.network[user1].append(user2)
        self.network[user2].append(user1)

    def get_friends(self, user_id):
        """Get direct friends - O(1)"""
        return self.network.get(user_id, [])

    def mutual_friends(self, user1, user2):
        """Find mutual friends - O(n)"""
        friends1 = set(self.get_friends(user1))
        friends2 = set(self.get_friends(user2))
        return friends1 & friends2

    def friend_suggestions(self, user_id):
        """Suggest friends of friends - O(n*m)"""
        friends = set(self.get_friends(user_id))
        suggestions = set()

        for friend in friends:
            for friend_of_friend in self.get_friends(friend):
                if friend_of_friend != user_id and friend_of_friend not in friends:
                    suggestions.add(friend_of_friend)

        return suggestions

# Usage
social = SocialNetwork()
social.add_friendship("Alice", "Bob")
social.add_friendship("Bob", "Charlie")
social.add_friendship("Alice", "David")
social.add_friendship("Charlie", "Eve")

print(f"Alice's friends: {social.get_friends('Alice')}")
print(f"Suggested for Alice: {social.friend_suggestions('Alice')}")
```

## Breadth-First Search (BFS)

```python
from collections import deque

def bfs(graph, start):
    """BFS traversal - O(V + E)

    Real-time: Find shortest path in unweighted graph
    """
    visited = set()
    queue = deque([start])
    visited.add(start)
    result = []

    while queue:
        vertex = queue.popleft()
        result.append(vertex)

        for neighbor, _ in graph.get_neighbors(vertex):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return result

def shortest_path_bfs(graph, start, end):
    """Find shortest path using BFS - O(V + E)

    Real-time: Navigation systems, social connections
    """
    if start == end:
        return [start]

    visited = {start}
    queue = deque([(start, [start])])

    while queue:
        vertex, path = queue.popleft()

        for neighbor, _ in graph.get_neighbors(vertex):
            if neighbor not in visited:
                new_path = path + [neighbor]

                if neighbor == end:
                    return new_path

                visited.add(neighbor)
                queue.append((neighbor, new_path))

    return None  # No path found
```

## Depth-First Search (DFS)

```python
def dfs(graph, start, visited=None):
    """DFS traversal - O(V + E)

    Real-time: Maze solving, cycle detection
    """
    if visited is None:
        visited = set()

    visited.add(start)
    result = [start]

    for neighbor, _ in graph.get_neighbors(start):
        if neighbor not in visited:
            result.extend(dfs(graph, neighbor, visited))

    return result

def has_cycle_directed(graph):
    """Detect cycle in directed graph - O(V + E)

    Real-time: Detect circular dependencies
    """
    visited = set()
    rec_stack = set()

    def dfs_cycle(vertex):
        visited.add(vertex)
        rec_stack.add(vertex)

        for neighbor, _ in graph.get_neighbors(vertex):
            if neighbor not in visited:
                if dfs_cycle(neighbor):
                    return True
            elif neighbor in rec_stack:
                return True

        rec_stack.remove(vertex)
        return False

    for vertex in graph.graph:
        if vertex not in visited:
            if dfs_cycle(vertex):
                return True

    return False
```

## Dijkstra's Algorithm (Shortest Path)

```python
import heapq

def dijkstra(graph, start):
    """Find shortest paths from start to all vertices - O((V + E) log V)

    Real-time: GPS navigation, network routing
    """
    distances = {vertex: float('infinity') for vertex in graph.graph}
    distances[start] = 0

    pq = [(0, start)]
    visited = set()

    while pq:
        current_dist, current_vertex = heapq.heappop(pq)

        if current_vertex in visited:
            continue

        visited.add(current_vertex)

        for neighbor, weight in graph.get_neighbors(current_vertex):
            distance = current_dist + weight

            if distance < distances[neighbor]:
                distances[neighbor] = distance
                heapq.heappush(pq, (distance, neighbor))

    return distances

# Real-time: Delivery route optimization
delivery_map = Graph(directed=False)
delivery_map.add_edge("Warehouse", "StoreA", 5)
delivery_map.add_edge("Warehouse", "StoreB", 3)
delivery_map.add_edge("StoreA", "StoreC", 2)
delivery_map.add_edge("StoreB", "StoreC", 4)
delivery_map.add_edge("StoreB", "StoreD", 6)

shortest = dijkstra(delivery_map, "Warehouse")
print(f"Shortest distances from Warehouse: {shortest}")
```

---

# Chapter 8: Hashing

## Hash Tables / Hash Maps

Hash tables provide O(1) average-case lookup, insertion, and deletion through key-value mapping.

### Real-Time Example: Caching System

```python
class LRUCache:
    """Least Recently Used Cache - O(1) operations

    Real-time: Web page caching, database query cache
    """
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = {}
        self.order = []

    def get(self, key):
        """Get value by key - O(1)"""
        if key not in self.cache:
            return -1

        # Move to end (most recently used)
        self.order.remove(key)
        self.order.append(key)
        return self.cache[key]

    def put(self, key, value):
        """Insert or update - O(1)"""
        if key in self.cache:
            self.order.remove(key)
        elif len(self.cache) >= self.capacity:
            # Remove least recently used
            lru_key = self.order.pop(0)
            del self.cache[lru_key]

        self.cache[key] = value
        self.order.append(key)

    def display(self):
        """Show cache state"""
        print(f"Cache: {self.cache}")
        print(f"Order (LRU -> MRU): {self.order}")

# Usage
cache = LRUCache(3)
cache.put("page1", "Home")
cache.put("page2", "About")
cache.put("page3", "Contact")
cache.display()

cache.get("page1")  # Access page1
cache.put("page4", "Products")  # Evicts page2
cache.display()
```

### Hash Set for Duplicate Detection

```python
def find_duplicates(arr):
    """Find all duplicates - O(n)

    Real-time: Detect duplicate transactions
    """
    seen = set()
    duplicates = set()

    for item in arr:
        if item in seen:
            duplicates.add(item)
        else:
            seen.add(item)

    return list(duplicates)

# Example: Transaction IDs
transactions = [101, 102, 103, 102, 104, 103, 105]
dupes = find_duplicates(transactions)
print(f"Duplicate transactions: {dupes}")
```

### Two Sum Problem

```python
def two_sum(nums, target):
    """Find two numbers that sum to target - O(n)

    Real-time: Find complementary products, pair matching
    """
    seen = {}

    for i, num in enumerate(nums):
        complement = target - num

        if complement in seen:
            return [seen[complement], i]

        seen[num] = i

    return None

# Example: Find pair of products with combined discount
prices = [10, 15, 3, 7, 20]
target_discount = 17
result = two_sum(prices, target_discount)
print(f"Indices: {result}, Values: [{prices[result[0]]}, {prices[result[1]]}]")
```

### Substring Patterns (Rabin-Karp)

```python
def rabin_karp(text, pattern):
    """Pattern matching using rolling hash - O(n + m)

    Real-time: Plagiarism detection, DNA sequence matching
    """
    n, m = len(text), len(pattern)
    if m > n:
        return []

    base = 256
    mod = 101
    pattern_hash = 0
    text_hash = 0
    h = pow(base, m - 1) % mod
    matches = []

    # Calculate initial hashes
    for i in range(m):
        pattern_hash = (base * pattern_hash + ord(pattern[i])) % mod
        text_hash = (base * text_hash + ord(text[i])) % mod

    # Slide the pattern
    for i in range(n - m + 1):
        if pattern_hash == text_hash:
            if text[i:i + m] == pattern:
                matches.append(i)

        if i < n - m:
            text_hash = (base * (text_hash - ord(text[i]) * h) + ord(text[i + m])) % mod
            if text_hash < 0:
                text_hash += mod

    return matches

# Example: Find all occurrences
document = "AABAACAADAABAABA"
pattern = "AABA"
positions = rabin_karp(document, pattern)
print(f"Pattern found at positions: {positions}")
```

---

# Chapter 9: Sorting Algorithms

## Bubble Sort

```python
def bubble_sort(arr):
    """Bubble sort - O(n²)

    Simple but inefficient. Good for small datasets.
    Real-time: Sorting small lists, teaching purposes
    """
    n = len(arr)

    for i in range(n):
        swapped = False

        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True

        if not swapped:
            break

    return arr

# Example: Sort scores
scores = [64, 34, 25, 12, 22, 11, 90]
print(f"Sorted: {bubble_sort(scores.copy())}")
```

## Selection Sort

```python
def selection_sort(arr):
    """Selection sort - O(n²)

    Real-time: Small datasets, memory-constrained environments
    """
    n = len(arr)

    for i in range(n):
        min_idx = i

        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j

        arr[i], arr[min_idx] = arr[min_idx], arr[i]

    return arr
```

## Insertion Sort

```python
def insertion_sort(arr):
    """Insertion sort - O(n²), but O(n) for nearly sorted

    Real-time: Nearly sorted data, online sorting
    """
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1

        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1

        arr[j + 1] = key

    return arr

# Example: Sort incoming time-series data
timestamps = [10, 12, 11, 13, 14, 13, 15]
print(f"Sorted timestamps: {insertion_sort(timestamps.copy())}")
```

## Merge Sort

```python
def merge_sort(arr):
    """Merge sort - O(n log n)

    Stable, predictable performance
    Real-time: External sorting, large datasets
    """
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])

    return merge(left, right)

def merge(left, right):
    """Merge two sorted arrays"""
    result = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    result.extend(left[i:])
    result.extend(right[j:])
    return result

# Example: Sort large dataset
data = [38, 27, 43, 3, 9, 82, 10]
print(f"Merge sorted: {merge_sort(data)}")
```

## Quick Sort

```python
def quick_sort(arr, low=0, high=None):
    """Quick sort - O(n log n) average, O(n²) worst

    Fast in practice, in-place sorting
    Real-time: General purpose sorting
    """
    if high is None:
        high = len(arr) - 1

    if low < high:
        pi = partition(arr, low, high)
        quick_sort(arr, low, pi - 1)
        quick_sort(arr, pi + 1, high)

    return arr

def partition(arr, low, high):
    """Partition array around pivot"""
    pivot = arr[high]
    i = low - 1

    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]

    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1

# Example: Sort user ratings
ratings = [4.5, 3.2, 5.0, 2.1, 4.8, 3.9]
print(f"Quick sorted: {quick_sort(ratings.copy())}")
```

## Heap Sort

```python
def heap_sort(arr):
    """Heap sort - O(n log n)

    In-place, no extra space needed
    Real-time: Priority-based processing
    """
    n = len(arr)

    # Build max heap
    for i in range(n // 2 - 1, -1, -1):
        heapify(arr, n, i)

    # Extract elements
    for i in range(n - 1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]
        heapify(arr, i, 0)

    return arr

def heapify(arr, n, i):
    """Maintain heap property"""
    largest = i
    left = 2 * i + 1
    right = 2 * i + 2

    if left < n and arr[left] > arr[largest]:
        largest = left

    if right < n and arr[right] > arr[largest]:
        largest = right

    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        heapify(arr, n, largest)
```

### Real-Time Example: Task Priority Queue

```python
import heapq

class TaskScheduler:
    """Priority-based task scheduling using heap

    Real-time: Job scheduling, event processing
    """
    def __init__(self):
        self.tasks = []
        self.counter = 0

    def add_task(self, priority, task_name):
        """Add task with priority - O(log n)"""
        # Use counter to maintain insertion order for same priority
        heapq.heappush(self.tasks, (priority, self.counter, task_name))
        self.counter += 1

    def get_next_task(self):
        """Get highest priority task - O(log n)"""
        if self.tasks:
            priority, _, task_name = heapq.heappop(self.tasks)
            return task_name, priority
        return None, None

    def peek_next(self):
        """View next task without removing - O(1)"""
        if self.tasks:
            priority, _, task_name = self.tasks[0]
            return task_name, priority
        return None, None

# Usage
scheduler = TaskScheduler()
scheduler.add_task(3, "Send email")
scheduler.add_task(1, "Critical bug fix")
scheduler.add_task(2, "Update documentation")
scheduler.add_task(1, "Security patch")

print("Processing tasks in priority order:")
while True:
    task, priority = scheduler.get_next_task()
    if task is None:
        break
    print(f"Priority {priority}: {task}")
```

---

# Chapter 10: Searching Algorithms

## Linear Search

```python
def linear_search(arr, target):
    """Linear search - O(n)

    Real-time: Unsorted data, small datasets
    """
    for i, value in enumerate(arr):
        if value == target:
            return i
    return -1

# Example: Find user in unsorted list
user_ids = [1005, 1002, 1008, 1001, 1003]
position = linear_search(user_ids, 1008)
print(f"User found at index: {position}")
```

## Binary Search

```python
def binary_search(arr, target):
    """Binary search - O(log n)

    Requires sorted array
    Real-time: Database indexing, dictionary lookup
    """
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = (left + right) // 2

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1

def binary_search_recursive(arr, target, left=0, right=None):
    """Recursive binary search"""
    if right is None:
        right = len(arr) - 1

    if left > right:
        return -1

    mid = (left + right) // 2

    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, right)
    else:
        return binary_search_recursive(arr, target, left, mid - 1)

# Example: Find product by ID
product_ids = [101, 105, 110, 115, 120, 125, 130]
index = binary_search(product_ids, 115)
print(f"Product at index: {index}")
```

## Binary Search Variations

```python
def find_first_occurrence(arr, target):
    """Find first occurrence in sorted array with duplicates - O(log n)"""
    left, right = 0, len(arr) - 1
    result = -1

    while left <= right:
        mid = (left + right) // 2

        if arr[mid] == target:
            result = mid
            right = mid - 1  # Continue searching left
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return result

def find_last_occurrence(arr, target):
    """Find last occurrence - O(log n)"""
    left, right = 0, len(arr) - 1
    result = -1

    while left <= right:
        mid = (left + right) // 2

        if arr[mid] == target:
            result = mid
            left = mid + 1  # Continue searching right
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return result

def count_occurrences(arr, target):
    """Count occurrences using binary search - O(log n)"""
    first = find_first_occurrence(arr, target)
    if first == -1:
        return 0

    last = find_last_occurrence(arr, target)
    return last - first + 1

# Example: Count duplicate log entries
logs = [100, 200, 200, 200, 300, 400, 400, 500]
count = count_occurrences(logs, 200)
print(f"Occurrence count: {count}")
```

## Jump Search

```python
import math

def jump_search(arr, target):
    """Jump search - O(√n)

    Better than linear, simpler than binary for some cases
    Real-time: Sorted data where binary search overhead isn't justified
    """
    n = len(arr)
    step = int(math.sqrt(n))
    prev = 0

    # Jump to find block
    while arr[min(step, n) - 1] < target:
        prev = step
        step += int(math.sqrt(n))
        if prev >= n:
            return -1

    # Linear search in block
    while arr[prev] < target:
        prev += 1
        if prev == min(step, n):
            return -1

    if arr[prev] == target:
        return prev

    return -1
```

## Interpolation Search

```python
def interpolation_search(arr, target):
    """Interpolation search - O(log log n) for uniform distribution

    Better than binary for uniformly distributed data
    Real-time: Numerical databases, time-series data
    """
    low, high = 0, len(arr) - 1

    while low <= high and target >= arr[low] and target <= arr[high]:
        if low == high:
            if arr[low] == target:
                return low
            return -1

        # Estimate position
        pos = low + int(((high - low) / (arr[high] - arr[low])) * (target - arr[low]))

        if arr[pos] == target:
            return pos
        elif arr[pos] < target:
            low = pos + 1
        else:
            high = pos - 1

    return -1

# Example: Search in uniformly distributed IDs
ids = [1000, 2000, 3000, 4000, 5000, 6000, 7000, 8000, 9000]
result = interpolation_search(ids, 5000)
print(f"Found at: {result}")
```

---

# Chapter 11: Dynamic Programming

## Introduction to Dynamic Programming

Dynamic Programming (DP) is an optimization technique that solves complex problems by breaking them into simpler subproblems and storing results to avoid redundant calculations.

### Fibonacci Sequence

```python
# Naive recursive - O(2ⁿ)
def fibonacci_naive(n):
    if n <= 1:
        return n
    return fibonacci_naive(n - 1) + fibonacci_naive(n - 2)

# Memoization (Top-down DP) - O(n)
def fibonacci_memo(n, memo=None):
    if memo is None:
        memo = {}

    if n in memo:
        return memo[n]

    if n <= 1:
        return n

    memo[n] = fibonacci_memo(n - 1, memo) + fibonacci_memo(n - 2, memo)
    return memo[n]

# Tabulation (Bottom-up DP) - O(n)
def fibonacci_tab(n):
    if n <= 1:
        return n

    dp = [0] * (n + 1)
    dp[1] = 1

    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]

# Space-optimized - O(n) time, O(1) space
def fibonacci_optimized(n):
    if n <= 1:
        return n

    prev, curr = 0, 1

    for _ in range(2, n + 1):
        prev, curr = curr, prev + curr

    return curr

print(f"Fib(10) = {fibonacci_optimized(10)}")
```

### Real-Time Example: Climbing Stairs

```python
def climb_stairs(n):
    """Ways to climb n stairs (1 or 2 steps at a time) - O(n)

    Real-time: Path counting, decision trees
    """
    if n <= 2:
        return n

    dp = [0] * (n + 1)
    dp[1] = 1
    dp[2] = 2

    for i in range(3, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]

# Example: 5 stairs can be climbed in 8 ways
ways = climb_stairs(5)
print(f"Ways to climb 5 stairs: {ways}")
```

## 0/1 Knapsack Problem

```python
def knapsack(weights, values, capacity):
    """0/1 Knapsack - O(n * capacity)

    Real-time: Resource allocation, budget optimization
    """
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for w in range(capacity + 1):
            if weights[i - 1] <= w:
                dp[i][w] = max(
                    values[i - 1] + dp[i - 1][w - weights[i - 1]],
                    dp[i - 1][w]
                )
            else:
                dp[i][w] = dp[i - 1][w]

    return dp[n][capacity]

def knapsack_with_items(weights, values, capacity):
    """Returns maximum value and selected items"""
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    # Fill DP table
    for i in range(1, n + 1):
        for w in range(capacity + 1):
            if weights[i - 1] <= w:
                dp[i][w] = max(
                    values[i - 1] + dp[i - 1][w - weights[i - 1]],
                    dp[i - 1][w]
                )
            else:
                dp[i][w] = dp[i - 1][w]

    # Backtrack to find items
    selected = []
    w = capacity
    for i in range(n, 0, -1):
        if dp[i][w] != dp[i - 1][w]:
            selected.append(i - 1)
            w -= weights[i - 1]

    return dp[n][capacity], selected[::-1]

# Example: Package delivery optimization
weights = [2, 3, 4, 5]
values = [3, 4, 5, 6]
capacity = 8

max_value, items = knapsack_with_items(weights, values, capacity)
print(f"Maximum value: {max_value}")
print(f"Selected items (indices): {items}")
```

## Longest Common Subsequence

```python
def lcs(text1, text2):
    """Longest Common Subsequence - O(m * n)

    Real-time: Diff tools, DNA sequence alignment
    """
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    return dp[m][n]

def lcs_string(text1, text2):
    """Return the actual LCS string"""
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    # Backtrack to build LCS
    lcs = []
    i, j = m, n
    while i > 0 and j > 0:
        if text1[i - 1] == text2[j - 1]:
            lcs.append(text1[i - 1])
            i -= 1
            j -= 1
        elif dp[i - 1][j] > dp[i][j - 1]:
            i -= 1
        else:
            j -= 1

    return ''.join(reversed(lcs))

# Example: Version comparison
version1 = "ABCDGH"
version2 = "AEDFHR"
common = lcs_string(version1, version2)
print(f"Common subsequence: {common}")
```

## Coin Change Problem

```python
def coin_change(coins, amount):
    """Minimum coins to make amount - O(n * amount)

    Real-time: Making change, resource optimization
    """
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0

    for coin in coins:
        for i in range(coin, amount + 1):
            dp[i] = min(dp[i], dp[i - coin] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1

def coin_change_ways(coins, amount):
    """Count ways to make amount - O(n * amount)"""
    dp = [0] * (amount + 1)
    dp[0] = 1

    for coin in coins:
        for i in range(coin, amount + 1):
            dp[i] += dp[i - coin]

    return dp[amount]

# Example: Vending machine
coins = [1, 5, 10, 25]
amount = 63
min_coins = coin_change(coins, amount)
ways = coin_change_ways(coins, amount)
print(f"Minimum coins for {amount}¢: {min_coins}")
print(f"Number of ways: {ways}")
```

## Edit Distance (Levenshtein Distance)

```python
def edit_distance(word1, word2):
    """Minimum edits to convert word1 to word2 - O(m * n)

    Real-time: Spell checker, autocorrect
    """
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Initialize base cases
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j

    # Fill DP table
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(
                    dp[i - 1][j],      # Delete
                    dp[i][j - 1],      # Insert
                    dp[i - 1][j - 1]   # Replace
                )

    return dp[m][n]

# Example: Spell correction
typo = "kitten"
correct = "sitting"
edits = edit_distance(typo, correct)
print(f"Edit distance between '{typo}' and '{correct}': {edits}")
```

---

# Chapter 12: Advanced Topics

## Trie (Prefix Tree)

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end_of_word = False

class Trie:
    """Trie for efficient string operations

    Real-time: Autocomplete, spell checker, IP routing
    """
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        """Insert word - O(m) where m is word length"""
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end_of_word = True

    def search(self, word):
        """Search exact word - O(m)"""
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end_of_word

    def starts_with(self, prefix):
        """Check if prefix exists - O(m)"""
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True

    def autocomplete(self, prefix):
        """Get all words with given prefix"""
        node = self.root
        for char in prefix:
            if char not in node.children:
                return []
            node = node.children[char]

        return self._find_words(node, prefix)

    def _find_words(self, node, prefix):
        """Helper to find all words from node"""
        words = []
        if node.is_end_of_word:
            words.append(prefix)

        for char, child in node.children.items():
            words.extend(self._find_words(child, prefix + char))

        return words

# Example: Search engine autocomplete
search_trie = Trie()
keywords = ["python", "programming", "program", "progress", "project"]
for keyword in keywords:
    search_trie.insert(keyword)

suggestions = search_trie.autocomplete("pro")
print(f"Autocomplete for 'pro': {suggestions}")
```

## Union-Find (Disjoint Set)

```python
class UnionFind:
    """Union-Find for connectivity problems

    Real-time: Network connectivity, social groups
    """
    def __init__(self, size):
        self.parent = list(range(size))
        self.rank = [0] * size

    def find(self, x):
        """Find root with path compression - O(α(n))"""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        """Union by rank - O(α(n))"""
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return False

        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1

        return True

    def connected(self, x, y):
        """Check if connected - O(α(n))"""
        return self.find(x) == self.find(y)

# Example: Network connectivity
network = UnionFind(6)
network.union(0, 1)
network.union(1, 2)
network.union(3, 4)

print(f"0 and 2 connected: {network.connected(0, 2)}")
print(f"0 and 3 connected: {network.connected(0, 3)}")
```

## Segment Tree

```python
class SegmentTree:
    """Segment tree for range queries

    Real-time: Range sum/min/max queries with updates
    """
    def __init__(self, arr):
        self.n = len(arr)
        self.tree = [0] * (4 * self.n)
        self._build(arr, 0, 0, self.n - 1)

    def _build(self, arr, node, start, end):
        """Build tree - O(n)"""
        if start == end:
            self.tree[node] = arr[start]
            return

        mid = (start + end) // 2
        left_child = 2 * node + 1
        right_child = 2 * node + 2

        self._build(arr, left_child, start, mid)
        self._build(arr, right_child, mid + 1, end)

        self.tree[node] = self.tree[left_child] + self.tree[right_child]

    def query(self, left, right):
        """Range sum query - O(log n)"""
        return self._query(0, 0, self.n - 1, left, right)

    def _query(self, node, start, end, left, right):
        """Helper for range query"""
        if right < start or left > end:
            return 0

        if left <= start and end <= right:
            return self.tree[node]

        mid = (start + end) // 2
        left_sum = self._query(2 * node + 1, start, mid, left, right)
        right_sum = self._query(2 * node + 2, mid + 1, end, left, right)

        return left_sum + right_sum

    def update(self, index, value):
        """Update value - O(log n)"""
        self._update(0, 0, self.n - 1, index, value)

    def _update(self, node, start, end, index, value):
        """Helper for update"""
        if start == end:
            self.tree[node] = value
            return

        mid = (start + end) // 2
        left_child = 2 * node + 1
        right_child = 2 * node + 2

        if index <= mid:
            self._update(left_child, start, mid, index, value)
        else:
            self._update(right_child, mid + 1, end, index, value)

        self.tree[node] = self.tree[left_child] + self.tree[right_child]

# Example: Server load monitoring
loads = [10, 20, 30, 40, 50]
seg_tree = SegmentTree(loads)
print(f"Total load (0-2): {seg_tree.query(0, 2)}")
seg_tree.update(1, 25)
print(f"After update: {seg_tree.query(0, 2)}")
```

## Bit Manipulation Techniques

```python
class BitManipulation:
    """Common bit manipulation operations

    Real-time: Flags, permissions, compression
    """

    @staticmethod
    def set_bit(num, pos):
        """Set bit at position to 1"""
        return num | (1 << pos)

    @staticmethod
    def clear_bit(num, pos):
        """Clear bit at position to 0"""
        return num & ~(1 << pos)

    @staticmethod
    def toggle_bit(num, pos):
        """Toggle bit at position"""
        return num ^ (1 << pos)

    @staticmethod
    def check_bit(num, pos):
        """Check if bit at position is 1"""
        return (num & (1 << pos)) != 0

    @staticmethod
    def count_set_bits(num):
        """Count number of 1s - O(log n)"""
        count = 0
        while num:
            count += num & 1
            num >>= 1
        return count

    @staticmethod
    def is_power_of_two(num):
        """Check if number is power of 2"""
        return num > 0 and (num & (num - 1)) == 0

    @staticmethod
    def find_single_number(arr):
        """Find number appearing once (others twice) - O(n)"""
        result = 0
        for num in arr:
            result ^= num
        return result

# Example: User permissions system
class Permissions:
    READ = 1 << 0    # 0001
    WRITE = 1 << 1   # 0010
    EXECUTE = 1 << 2 # 0100
    DELETE = 1 << 3  # 1000

    def __init__(self):
        self.permissions = 0

    def grant(self, perm):
        self.permissions |= perm

    def revoke(self, perm):
        self.permissions &= ~perm

    def has_permission(self, perm):
        return (self.permissions & perm) == perm

user_perms = Permissions()
user_perms.grant(Permissions.READ | Permissions.WRITE)
print(f"Has READ: {user_perms.has_permission(Permissions.READ)}")
print(f"Has DELETE: {user_perms.has_permission(Permissions.DELETE)}")
```

## Backtracking: N-Queens Problem

```python
def solve_n_queens(n):
    """Solve N-Queens problem - O(n!)

    Real-time: Resource allocation, scheduling constraints
    """
    def is_safe(board, row, col):
        # Check column
        for i in range(row):
            if board[i] == col:
                return False

        # Check diagonals
        for i in range(row):
            if abs(board[i] - col) == abs(i - row):
                return False

        return True

    def backtrack(row):
        if row == n:
            solutions.append(board[:])
            return

        for col in range(n):
            if is_safe(board, row, col):
                board[row] = col
                backtrack(row + 1)
                board[row] = -1

    solutions = []
    board = [-1] * n
    backtrack(0)
    return solutions

# Example: 4-Queens
solutions = solve_n_queens(4)
print(f"Number of solutions for 4-Queens: {len(solutions)}")
print(f"First solution: {solutions[0]}")
```

## Conclusion

### Key Takeaways

1. **Choose the Right Data Structure**: Arrays for random access, linked lists for insertions/deletions, trees for hierarchical data, graphs for relationships

2. **Analyze Complexity**: Always consider both time and space complexity when choosing algorithms

3. **Practice Patterns**: Master common patterns like two pointers, sliding window, BFS/DFS, dynamic programming

4. **Real-World Applications**: Every concept has practical applications in software development

5. **Optimization**: Start with a working solution, then optimize based on constraints

### Next Steps

- Solve problems on platforms like LeetCode, HackerRank, CodeForces
- Implement data structures from scratch
- Analyze open-source code
- Build projects using these concepts
- Participate in coding competitions

### Resources for Further Learning

- Books: "Introduction to Algorithms" (CLRS), "Algorithm Design Manual"
- Online: LeetCode, GeeksforGeeks, Coursera, MIT OpenCourseWare
- Practice: Daily coding challenges, mock interviews
- Community: Join programming forums, attend meetups

---

**Thank you for reading!**

This guide covered fundamental to advanced DSA concepts with Python implementations and real-world examples. Keep practicing, and remember: consistent practice is the key to mastering DSA.

*Happy Coding!*

---

*Page Count: Approximately 55-60 pages when formatted*
*Last Updated: 2026*
