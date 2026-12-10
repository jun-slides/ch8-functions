---
layout: quote
---

# Parameters make functions flexible

Parameters let you pass information into a function:

```python {*|1|7|8|9}
def greet(name):
    print("=" * 20)
    print(f"Hello, {name}!")
    print("Welcome to the program!")
    print("=" * 20)

greet("Alice")
greet("Bob")
greet("Charlie")
```

<v-click>

[PREDICT] What will each call print?

</v-click>


---
layout: quote
---

# What happens on greet("Alice")

````md magic-move {lines:true}
```python {*|4|1|2}
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")
```

```python {2}
def greet(name):
    print(f"Hello, Alice!")

greet("Alice")
```

```python {2}
def greet(name):
    print(f"Hello, Alice!")   # Hello, Alice!

greet("Alice")
```

```python {*}
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")
```

````


---
layout: quote
---

# Multiple parameters

```python {*|4|5}
def describe_pet(name, animal, age):
    print(f"{name} is a {age}-year-old {animal}.")

describe_pet("Buddy", "dog", 3)
describe_pet("Whiskers", "cat", 5)
```

<v-click>

[QUESTION] Does the position of your *arguments* matter?

</v-click>
