---
layout: quote
---

# Exercise: Random Username Generator

Takes a name and returns a username with random numbers at the end.


---
layout: quote
---

# Instructions

<v-clicks>

1. Define `generate_username(name)` that returns a username.
2. Strip whitespace, lowercase the name, and append 4 random digits.
3. Example: `generate_username("Alice")` → `"alice3847"`

</v-clicks>


---
layout: quote
---

# Starting code

```python
import random

def generate_username(name):
    # Clean the name: strip whitespace, make lowercase
    # Combine with a random 4-digit number
    # Return the result
    pass

print(generate_username("Alice"))
print(generate_username("  Bob  "))
print(generate_username("Charlie"))
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
import random
```

```python {3-6}
import random

def generate_username(name):
    clean_name = name.strip().lower()
    number = random.randint(1000, 9999)
    return f"{clean_name}{number}"
```

```python {8-10}
import random

def generate_username(name):
    clean_name = name.strip().lower()
    number = random.randint(1000, 9999)
    return f"{clean_name}{number}"

print(generate_username("Alice"))
print(generate_username("  Bob  "))
print(generate_username("Charlie"))
```

```python {*}
import random

def generate_username(name):
    clean_name = name.strip().lower()
    number = random.randint(1000, 9999)
    return f"{clean_name}{number}"

print(generate_username("Alice"))
print(generate_username("  Bob  "))
print(generate_username("Charlie"))
```
````


---
layout: quote
---

# How the username is built

Take `"  Bob  "`:

````md magic-move {lines:true}
```python {*|8|4}
import random

def generate_username(name):
    clean_name = name.strip().lower()
    number = random.randint(1000, 9999)
    return f"{clean_name}{number}"

print(generate_username("  Bob  "))
```

```python {4}
import random

def generate_username(name):
    clean_name = '  Bob  '.strip().lower()
    number = random.randint(1000, 9999)
    return f"{clean_name}{number}"

print(generate_username("  Bob  "))
```

```python {4}
import random

def generate_username(name):
    clean_name = 'Bob'.lower()
    number = random.randint(1000, 9999)
    return f"{clean_name}{number}"

print(generate_username("  Bob  "))
```

```python {4|5}
import random

def generate_username(name):
    clean_name = 'bob'
    number = random.randint(1000, 9999)
    return f"{clean_name}{number}"

print(generate_username("  Bob  "))
```

```python {5|6}
import random

def generate_username(name):
    clean_name = 'bob'
    number = 3847
    return f"{clean_name}{number}"

print(generate_username("  Bob  "))
```

```python {6|8}
import random

def generate_username(name):
    clean_name = 'bob'
    number = 3847
    return f"bob3847"

print(generate_username("  Bob  "))
```

```python {8}
import random

def generate_username(name):
    clean_name = 'bob'
    number = 3847
    return f"bob3847"

print('bob3847')
```

```python {*}
import random

def generate_username(name):
    clean_name = name.strip().lower()
    number = random.randint(1000, 9999)
    return f"{clean_name}{number}"

print(generate_username("  Bob  "))
```

````


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] Run it a few times. Does the number change each time?

</v-click>

<v-click>

[MODIFY] Let the caller pass in how many digits they want at the end.

</v-click>
