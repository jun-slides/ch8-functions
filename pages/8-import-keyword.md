---
layout: quote
---

# The import keyword

<v-click>

So far all your code has lived in one file. As programs grow, you can put your functions in separate files and **import** them when you need them.

</v-click>

<v-click>

A file of Python code that you import from is called a **module**.

</v-click>

<v-click>

You've already used two: `import random` and `import math`.

</v-click>


---
layout: quote
zoom: 0.9
---

# Making your own module

Create a new file next to your main file and name it `my_tools.py`. We'll fill it with functions and variables you've already written in this chapter:

```python
# my_tools.py
EASY = 10
HARD = 5

def greet(name):
    print("=" * 20)
    print(f"Hello, {name}!")
    print("Welcome to the program!")
    print("=" * 20)

def double(number):
    return number * 2

def celsius_to_fahrenheit(c):
    return (c * 9 / 5) + 32

def percentage(number, percent):
    return (number * percent) / 100
```


---
layout: quote
---

# What goes in a module

<v-click>

Keep this file to definitions only (no function calls or `print()` tests at the bottom), because anything outside a function runs the moment another file imports it.

</v-click>

<v-click>

[QUESTION] Which things in this file are functions, and which are variables?

</v-click>


---
layout: quote
zoom: 0.8
---

# Way 1: import the whole module

```python
# main.py
import my_tools

my_tools.greet("Alice")
print(my_tools.double(21))
print(my_tools.celsius_to_fahrenheit(37))
print(my_tools.HARD)
```

<v-click>

```text
====================
Hello, Alice!
Welcome to the program!
====================
42
98.6
5
```

</v-click>


---
layout: quote
---

# What the dot means

<v-click>

The dot means "look inside". `my_tools.greet` means "the `greet` that lives inside `my_tools`". Notice it works for both functions and variables.

</v-click>


---
layout: quote
---

# Analogy: the toolbox

<v-click>

`import my_tools` carries the whole toolbox into the room. You still have to reach into the toolbox to grab a tool, and that's what the dot does.

</v-click>

<v-click>

[TRY IT] Run the code above, then change `my_tools.greet("Alice")` to just `greet("Alice")`. What happens, and why?

</v-click>

<v-click>

[MODIFY] Print how many turns the player gets on `EASY` mode, and the double of that.

</v-click>


---
layout: quote
zoom: 0.85
---

# Way 2: give the module a nickname with as

Typing `my_tools.` every time gets tedious. Use `as` to give the module a shorter alias:

```python
import my_tools as mt

mt.greet("Bob")
print(mt.percentage(200, 15))
print(mt.EASY)
```

<v-click>

```text
====================
Hello, Bob!
Welcome to the program!
====================
30.0
10
```

</v-click>


---
layout: quote
---

# Nicknames in real projects

<v-click>

Everything works the same, just with the shorter name. You'll see this a lot in real projects, for example `import pandas as pd`.

</v-click>

<v-click>

[PREDICT] After `import my_tools as mt`, will `my_tools.greet("Bob")` still work? Try it and see.

</v-click>


---
layout: quote
---

# Way 3: import only what you need

If you only need a couple of things, pull them out by name with `from ... import ...`. Separate the names with commas:

```python
from my_tools import double, celsius_to_fahrenheit, HARD

print(double(21))
print(celsius_to_fahrenheit(100))
print(HARD)
```

<v-click>

```text
42
212.0
5
```

</v-click>


---
layout: quote
---

# Way 3: no prefix

<v-click>

Now you use the names directly, with no `my_tools.` in front. Only the names you listed are available.

</v-click>

<v-click>

[PREDICT] In this file, what happens if you call `greet("Alice")`? Why?

</v-click>


---
layout: quote
---

# Way 3 with built-in modules

This works with built-in modules too. Remember `paint_calc`? It used `math.ceil()`:

```python {*|1-3|5-7}
# Before
import math
cans_to_buy = math.ceil(num_cans)

# After
from math import ceil
cans_to_buy = ceil(num_cans)
```

<v-click>

[MODIFY] Rewrite your `generate_username` function to use `from random import randint` instead of `import random`.

</v-click>


---
layout: quote
zoom: 0.85
---

# Way 4: import everything with *

The `*` means "everything". It imports every function and variable from the module, all with no prefix:

```python
from my_tools import *

greet("Charlie")
print(double(5))
print(percentage(200, 15))
print(EASY)
```

<v-click>

```text
====================
Hello, Charlie!
Welcome to the program!
====================
10
30.0
10
```

</v-click>


---
layout: quote
---

# The catch with star imports

It's short, but you can't tell where a name came from just by reading the code, and an imported name can silently replace one of your own:

```python {*|1-2|4|6}
def greet(name):
    print(f"Hey {name}")

from my_tools import *

greet("Alice")  # which greet runs?
```

<v-click>

[PREDICT] Which `greet` runs, yours or the one from `my_tools`? Run it to check.

</v-click>

<v-click>

[QUESTION] Imagine a big program that star-imports five different modules. Why would that make bugs hard to track down?

</v-click>


---
layout: quote
---

# Which one should I use?

<v-clicks>

- `import module` is the safest. You can always see where a name comes from.
- `import module as short_name` is the same, with less typing.
- `from module import name1, name2` is great when you only need a few things and use them a lot.
- `from module import *` is fine for quick experiments, but avoid it in real projects.

</v-clicks>
