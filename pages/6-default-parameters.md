---
layout: quote
---

# Default parameters

You can give parameters default values. They're used when the caller doesn't provide them:

```python {*|1|4|5|6}
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("Alice")              # Hello, Alice!
greet("Bob", "Hi")          # Hi, Bob!
greet("Charlie", "Hey")     # Hey, Charlie!
```

<v-click>

[TRY IT] Try calling with and without the second argument.

</v-click>


---
layout: quote
---

# What the default does

````md magic-move {lines:true}
```python {*|4|1|2}
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("Alice")
```

```python {2}
def greet(name, greeting="Hello"):
    print(f"Hello, {name}!")

greet("Alice")
```

```python {2}
def greet(name, greeting="Hello"):
    print(f"Hello, Alice!")

greet("Alice")
```

```python {*}
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("Alice")
```

````


---
layout: quote
---

# Defaults come last

**Rule:** Default parameters must come after non-default parameters.

```python {*|8|9|10}
def make_drink(base, size="medium", ice=True):
    if ice:
        print(f"{size} {base} with ice")
    else:
        print(f"{size} {base}")


make_drink("coffee")
make_drink("tea", "large")
make_drink("lemonade", "small", False)
```
