# 🐍 Python Quick Reference

## 🔹 1. Built-in Functions (always available)
```python
abs(x)        # absolute value
all(iter)     # True if all elements True
any(iter)     # True if any element True
bin(x)        # int → binary string
bool(x)       # convert to boolean
chr(x)        # int → Unicode char
ord(c)        # char → Unicode int
divmod(a,b)   # (a//b, a%b)
enumerate(iter)  # index + value iterator
eval(str)     # evaluate string (⚠️ careful)
exec(str)     # execute string code (⚠️ careful)
filter(fn, iter)   # filter by fn
map(fn, iter)      # apply fn to each
zip(a,b,...)  # combine iterables
sum(iter)     # sum
max(iter)     # max value
min(iter)     # min value
len(x)        # length
pow(a,b,mod)  # power (with mod optional)
round(x, nd)  # round number
sorted(iter)  # sorted list
reversed(iter) # reverse iterator
range(start, stop, step) # range generator
type(x)       # type of value
isinstance(x, cls) # check type
id(x)         # memory ID
hash(x)       # hash value
input()       # read from user
print()       # print
open("f.txt") # file I/O
help(obj)     # docs
dir(obj)      # attributes + methods
globals(), locals() # variable dicts
```
## 🔹 2. Strings
```python
s = " hello world "
s.upper(), s.lower(), s.title(), s.capitalize()
s.strip(), s.lstrip(), s.rstrip()
s.replace("old","new")
s.split(" "), " ".join(list)
s.find("he"), s.rfind("he")
s.startswith("he"), s.endswith("ld")
s.count("o")
s.isdigit(), s.isalpha(), s.isalnum(), s.isspace()
```

## 🔹 3. Lists
```python
lst = [1,2,3]
lst.append(x), lst.extend([4,5])
lst.insert(i,x)
lst.remove(x), lst.pop(i), lst.clear()
lst.index(x), lst.count(x)
lst.sort(), lst.reverse()
```

## 🔹 4. Tuples
```python
t = (1,2,3)
len(t), t.index(x), t.count(x)
```

## 🔹 5. Sets
```python
s = {1,2,3}
s.add(x), s.update([4,5])
s.remove(x), s.discard(x), s.pop(), s.clear()
s.union(s2), s.intersection(s2), s.difference(s2), s.symmetric_difference(s2)
```

## 🔹 6. Dictionaries
```python
d = {"a":1,"b":2}
d.keys(), d.values(), d.items()
d.get("a", default)
d.pop("a"), d.popitem(), d.clear()
d.update({"c":3})
```
## 🔹 7. Itertools
```python
from itertools import permutations, combinations, product, accumulate, groupby
permutations([1,2,3])
combinations([1,2,3], 2)
product([1,2],[3,4])
```
## 🔹 8. Math / Random
```python
import math, random
math.sqrt(25), math.factorial(5), math.gcd(12,18), math.lcm(12,18)
math.floor(3.7), math.ceil(3.7), math.trunc(3.7)
random.random(), random.randint(1,10)
random.choice([1,2,3]), random.shuffle(lst)
```
## 🔹 9. Collections
```python
from collections import Counter, defaultdict, deque, namedtuple
Counter("aabbc")      # freq count
defaultdict(int)      # auto dict
deque([1,2,3]).appendleft(0), pop(), popleft()
```
## 🔹 10. Time / Date
```python
import time, datetime
time.time()              # epoch
time.sleep(1)            # delay
datetime.datetime.now()  # current date-time
```

## 🔹 11. File I/O
```python
with open("file.txt","r") as f:
    data = f.read()
with open("file.txt","w") as f:
    f.write("hello")
```
## 🔹 12. OS / Sys
```python
import os, sys
os.getcwd(), os.listdir()
os.remove("file.txt")
sys.argv, sys.exit()
```
## 🔹 13. Regex
```python
import re
re.match(r"^a","abc")
re.search(r"bc","abc")
re.findall(r"\d+","a1b2c3")
re.sub(r"\d","*","a1b2")
```
## 🔹 14. JSON
```python
import json
json.dumps(obj)    # dict → JSON str
json.loads(str)    # JSON str → dict
```
## 🔹 15. Advanced (OOP, Functional, etc.)
```python
@staticmethod, @classmethod, @property
__init__, __str__, __repr__
lambda functions
List/dict/set comprehensions
Generators (yield)
```