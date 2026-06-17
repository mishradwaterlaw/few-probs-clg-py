# Units 4 & 5 Practice Problems — Strings, Lists, Tuples, Dictionaries, Classes & Objects

Source: *Problem Solving and Python Programming* (Balagurusamy) — Chapter 5 (Strings and Lists), Chapter 6 (Tuples and Dictionaries), Chapter 8 (Classes and Objects). These are every "Review Exercise" program question in the book that maps to the Unit 4 / Unit 5 topics in the 24CS112/24CS212 syllabus. The book's original solutions are written in Python 2 style (`print` statements, `raw_input`, `cmp`, `has_key`); each one below has been rewritten in clean, runnable Python 3 with comments, and tested.

---

## Unit 4 — Strings and Lists

### Q1. Find duplicate characters in a given string

A character is a duplicate the second time it shows up. Walk through the string once, remembering characters already seen in a `set`; anything seen a second time goes into a `duplicates` set (sets keep results unique automatically).

```python
def find_duplicates(s):
    seen = set()          # characters encountered so far
    duplicates = set()    # characters that repeated
    for ch in s:
        if ch in seen:
            duplicates.add(ch)
        else:
            seen.add(ch)
    return duplicates

text = "java"
print("Duplicate characters:", find_duplicates(text))
# Output: Duplicate characters: {'a'}
```

### Q2. Check whether a string is a palindrome

A palindrome reads the same forwards and backwards, so reverse the string with slicing (`[::-1]`) and compare it to the original.

```python
def is_palindrome(s):
    return s == s[::-1]   # slice with step -1 reverses the string

word = input("Enter a string: ")
if is_palindrome(word):
    print("String is a Palindrome")
else:
    print("String is not a Palindrome")
```

### Q3. Remove punctuation from a string

Python's `string` module already lists every punctuation character in `string.punctuation`. Build the result by keeping only characters that are *not* in that set.

```python
import string

def remove_punctuation(s):
    # keep a character only if it is NOT punctuation
    return "".join(ch for ch in s if ch not in string.punctuation)

text = input("Enter a string: ")
print(remove_punctuation(text))
# Input : '~~(#)[Hey!: how}^ are#*$ y*@o#u'
# Output: Hey how are you
```

### Q4. Transpose a matrix (list of lists)

Transposing swaps rows and columns: element `a[i][j]` becomes `result[j][i]`. Pre-build an empty result of the flipped shape (cols × rows), then copy values across with a nested loop.

```python
def transpose(matrix):
    rows = len(matrix)
    cols = len(matrix[0])
    result = [[0] * rows for _ in range(cols)]   # flipped dimensions
    for i in range(rows):
        for j in range(cols):
            result[j][i] = matrix[i][j]           # swap row/col index
    return result

a = [[4, 8],
     [3, 19],
     [15, 6]]

for row in transpose(a):
    print(row)
# Output:
# [4, 3, 15]
# [8, 19, 6]
```

### Q5. Add two matrices

Matrix addition just adds corresponding elements: `result[i][j] = a[i][j] + b[i][j]`. Both matrices must have the same shape, so a result matrix of zeros with that shape is built first and filled in.

```python
def add_matrices(a, b):
    rows, cols = len(a), len(a[0])
    result = [[0] * cols for _ in range(rows)]
    for i in range(rows):
        for j in range(cols):
            result[i][j] = a[i][j] + b[i][j]
    return result

a = [[4, 8, 18], [3, 19, 12], [15, 6, 9]]
b = [[8, 32, 23], [12, 1, 15], [5, 12, 3]]

for row in add_matrices(a, b):
    print(row)
# Output:
# [12, 40, 41]
# [15, 20, 27]
# [20, 18, 12]
```

### Q6. Demonstrate various string functions and operations

A single walkthrough of the common string toolkit: `len`, `index`, `count`, slicing (including reverse slicing), case conversion, `startswith`/`endswith`, and `split`.

```python
text = "python program"

print("Length:", len(text))                      # 14
print("Index of first 'o':", text.index("o"))    # 4
print("Count of 'o':", text.count("o"))           # 2
print("Slice [2:9]:", text[2:9])                  # 'thon pr'
print("Reversed:", text[::-1])                    # step -1 reverses the string
print("Upper case:", text.upper())
print("Starts with 'python'?", text.startswith("python"))
print("Ends with 'program'?", text.endswith("program"))
print("Split on space:", text.split(" "))          # ['python', 'program']
print("Concatenation:", text + " demo")
```

### Q7. Demonstrate List functions and operations

A walkthrough of the common list toolkit: indexing, modifying an element, deleting, `len`, `max`/`min`, `sum`/average, `append`, `remove`, `sort`, `reverse`, and converting a string to a list of characters.

```python
lst = ['java', 'cloud', 1995, 2010]

print("Element at index 0:", lst[0])
lst[2] = 2001                       # modify an element in place
print("After modifying index 2:", lst)

del lst[2]                          # delete one element
print("After deleting index 2:", lst)
print("Length:", len(lst))

numbers = [3, 6, 9, 12, 15]
print("Max:", max(numbers), "Min:", min(numbers))
print("Sum:", sum(numbers), "Average:", sum(numbers) / len(numbers))

numbers.append(18)                  # add to the end
print("After append:", numbers)

numbers.remove(6)                   # remove by value, not by index
print("After remove(6):", numbers)

numbers.sort(reverse=True)          # sort descending
print("After sort (desc):", numbers)

numbers.reverse()                   # flip current order
print("After reverse:", numbers)

word_chars = list("python")         # string -> list of its characters
print("List from string:", word_chars)
```

---

## Unit 5 — Tuples and Dictionaries

### Q1. Build a dictionary of `{i: i*i}` for `i` from 1 to n

A dictionary comprehension is the most direct way to map each number to its square in one line, looping `i` over `range(1, n+1)` (inclusive of `n`).

```python
n = int(input("Enter n: "))
squares = {i: i * i for i in range(1, n + 1)}
print(squares)
# Input : 7
# Output: {1: 1, 2: 4, 3: 9, 4: 16, 5: 25, 6: 36, 7: 49}
```

### Q2. Function that returns a dictionary of cubes for keys 1 to 4

Same idea as Q1 but wrapped in a function and using `i**3` for the cube, with the range fixed to `1..4`.

```python
def cubes_dict():
    return {i: i ** 3 for i in range(1, 5)}

print(cubes_dict())
# Output: {1: 1, 2: 8, 3: 27, 4: 64}
```

### Q3. Split a tuple's values into two halves

Tuples support slicing just like lists. Find the midpoint with integer division, then slice `[:mid]` for the first half and `[mid:]` for the second.

```python
tup = (1, 3, 5, 7, 9, 2, 4, 6, 8, 10)
mid = len(tup) // 2

print(tup[:mid])   # first half
print(tup[mid:])   # second half
# Output:
# (1, 3, 5, 7, 9)
# (2, 4, 6, 8, 10)
```

### Q4. Build a new tuple containing only the even values from a given tuple

A generator expression filters the even numbers (`x % 2 == 0`), and wrapping it in `tuple(...)` collects the result back into a tuple.

```python
tup = (12, 7, 38, 56, 78)
even_tuple = tuple(x for x in tup if x % 2 == 0)
print(even_tuple)
# Output: (12, 38, 56, 78)
```

### Q5. Function that returns a tuple of cubes of numbers 1 to 15

A generator expression computes `i**3` for each `i` in `range(1, 16)`, and `tuple(...)` packages the results.

```python
def cubes_tuple():
    return tuple(i ** 3 for i in range(1, 16))

print(cubes_tuple())
# Output: (1, 8, 27, 64, 125, 216, 343, 512, 729, 1000, 1331, 1728, 2197, 2744, 3375)
```

### Q6. Demonstrate tuple functions and operations

A walkthrough of common tuple operations: concatenation, `len`, `max`/`min`, membership testing (`in`), slicing, `index`, and `count`. Note tuples are immutable — there is no `append`/`remove`.

```python
t1 = (1, 2, 3, 5, 7, 11)
t2 = ('aaa', 'pqr', 'uvw', 'zzz')

t3 = t1 + t2                         # concatenation creates a new tuple
print("Concatenated:", t3)
print("Lengths:", len(t1), len(t2))
print("Max of t1:", max(t1), "Min of t2:", min(t2))
print("'uvw' in t3?", "uvw" in t3)    # membership test
print("Slice t3[1:]:", t3[1:])
print("Index of 'pqr' in t3:", t3.index("pqr"))
print("Count of 3 in t3:", t3.count(3))

as_list = list(t3)                   # convert tuple -> list when mutation is needed
print("As list:", as_list)
```

### Q7. Demonstrate Dictionary functions and operations

A walkthrough of common dictionary operations: access, update, adding a new key, deleting a key with `del`, `get` (with a safe default instead of a `KeyError`), and `keys()`/`values()`.

```python
d = {'Lang': 'Python', 'Chap': 6}

print("Original:", d)
d['Chap'] = 8                  # update an existing key
d['Topic'] = 'OOP'             # add a new key
print("After update/add:", d)

del d['Lang']                  # delete a key
print("After delete:", d)

print("Safe lookup:", d.get('Missing', 'N/A'))   # avoids KeyError
print("Keys:", list(d.keys()))
print("Values:", list(d.values()))
```

---

## Unit 5 — Classes and Objects

### Q1. Class with `inputStr()`/`printStr()` methods that prints a string in upper case

Define a class that stores a string as an instance attribute (`self.text`), with one method to read it and another to print it transformed via `.upper()`.

```python
class UpperString:
    def __init__(self):
        self.text = ""               # instance attribute, starts empty

    def input_str(self):
        self.text = input("Enter a string: ")

    def print_str(self):
        print(self.text.upper())

obj = UpperString()
obj.input_str()
obj.print_str()
```

### Q2. Class `Rectangle` with `length`, `breadth`, and a perimeter method

The constructor (`__init__`) stores `length` and `breadth` as attributes when the object is created; `perimeter()` then just applies the formula `2 × (length + breadth)`.

```python
class Rectangle:
    def __init__(self, length, breadth):
        self.length = length
        self.breadth = breadth

    def perimeter(self):
        return 2 * (self.length + self.breadth)

r = Rectangle(10, 15)
print(r.perimeter())
# Output: 50
```

### Q3. `Animal` class with `legs()`; subclasses `Dog` (overrides) and `Tiger` (inherits)

`Dog` defines its own `legs()`, so calling it on a `Dog` object runs that version explicitly (overriding). `Tiger` defines nothing new, so Python falls back implicitly to the parent class `Animal`'s method.

```python
class Animal:
    def legs(self):
        print("Animal walks on its legs")

class Dog(Animal):
    def legs(self):                 # overrides Animal.legs()
        print("Dog walks on its legs")

class Tiger(Animal):
    pass                            # no override -> uses Animal's legs()

Dog().legs()      # explicit: Dog's own method runs
Tiger().legs()    # implicit: inherited Animal method runs
```

### Q4. Class `Employee` with subclasses `Engineer` and `Manager`, each defining `print_designation()`

The base class gives a default designation; each subclass overrides `print_designation()` to return its own label. This shows polymorphism — the same method name behaves differently per subclass.

```python
class Employee:
    def print_designation(self):
        return "Not Known"

class Engineer(Employee):
    def print_designation(self):
        return "Engineer"

class Manager(Employee):
    def print_designation(self):
        return "Manager"

e = Engineer()
m = Manager()
print(e.print_designation())   # Engineer
print(m.print_designation())   # Manager
```

### Q5. Demonstrate classes and their (class vs. instance) attributes

`person_count` is a class attribute — one shared copy that lives on the class itself and is incremented every time `__init__` runs, so it tracks how many objects have been created. `name`, `age`, `salary` are instance attributes — each object gets its own. `hasattr`, `setattr`, and `delattr` show how attributes can be inspected and modified dynamically.

```python
class Person:
    person_count = 0          # class attribute, shared by every instance

    def __init__(self, name, age, salary):
        self.name = name      # instance attribute
        self.age = age
        self.salary = salary
        Person.person_count += 1   # increments the shared counter

    def display(self):
        print(f"Person Name: {self.name}, Age: {self.age}, Salary: {self.salary}")

p1 = Person("Ruby", 24, 2000)
p2 = Person("Perl", 27, 5000)
p1.display()
p2.display()
print("Total number of persons:", Person.person_count)   # 2

print("Has attribute 'sex'?", hasattr(p1, "sex"))   # False
setattr(p1, "salary", 3000)                          # dynamically change a value
print("Updated salary:", p1.salary)
delattr(p1, "salary")                                # dynamically remove the attribute
print("Has 'salary' after delete?", hasattr(p1, "salary"))   # False
```

### Q6. Demonstrate inheritance and method overriding

`SubPerson` inherits from `PersonBase`, so it can call `person_method()` straight from the parent without redefining it. `my_method()` exists in both classes — Python always runs the most specific (subclass) version first, which is what "overriding" means.

```python
class PersonBase:
    person_attr = 150

    def __init__(self):
        print("Calling PersonBase constructor")

    def person_method(self):
        print("Calling PersonBase method")

    def my_method(self):
        print("Calling PersonBase's myMethod")

class SubPerson(PersonBase):
    def __init__(self):
        print("Calling SubPerson constructor")

    def sub_person_method(self):
        print("Calling SubPerson method")

    def my_method(self):                # overrides PersonBase.my_method
        print("Calling SubPerson's myMethod")

c = SubPerson()
c.sub_person_method()   # only exists on SubPerson
c.person_method()       # inherited as-is from PersonBase
c.my_method()           # overridden version runs, not PersonBase's
```

### Q7. Demonstrate multiple inheritance

`Route` inherits from two unrelated base classes at once: `CapacityComparator` (comparison/maximum-finding logic) and `NameLabel` (name storage logic). This is multiple inheritance — `Route` gets the combined behaviour of both parents without rewriting either.

```python
class CapacityComparator:
    """Base class 1: knows how to compare two objects by capacity."""
    def higher_capacity(self, other):
        return self if self.get_capacity() > other.get_capacity() else other

    @staticmethod
    def find_maximum(routes):
        best = routes[0]
        for route in routes:
            best = best.higher_capacity(route)
        return best

class NameLabel:
    """Base class 2: knows how to store and fetch a name."""
    def set_name(self, name):
        self.name = name

    def get_name(self):
        return self.name.upper()

class Route(CapacityComparator, NameLabel):     # multiple inheritance
    def __init__(self, destination, trips, capacity_per_trip):
        self.trips = trips
        self.capacity_per_trip = capacity_per_trip
        self.set_name(destination)              # method from NameLabel

    def get_capacity(self):
        return self.trips * self.capacity_per_trip

routes = [
    Route("Mumbai", 2, 75),
    Route("Pune", 1, 61),
    Route("Delhi", 7, 65),
]

for route in routes:
    print(f"To {route.get_name()}, carrying {route.get_capacity()} units")

best_route = CapacityComparator.find_maximum(routes)   # method from CapacityComparator
print(f"Highest capacity route: {best_route.get_name()} : {best_route.get_capacity()}")
```
Done
