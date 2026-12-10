---
layout: quote
---

# Exercise: Greeting Card

Prints a formatted greeting card for any name and message.


---
layout: quote
---

# Instructions

<v-clicks>

1. Define `greeting_card(name, message)` that prints a card like the one on the next slide
2. Call it twice with different names and messages

</v-clicks>


---
layout: quote
---

# Example output

```text
=========================
Dear Alice,
Happy Birthday!
=========================
```


---
layout: quote
---

# Starting code

```python
# step 1: create function header
# define a function named greeting_card
# the function takes two parameters name and message

# step 2 create function body
    # Print the separator line, name, message, separator


# step 3 call your function (already done for you)
greeting_card("Alice", "Happy Birthday!")
greeting_card("Bob", "Congratulations!")
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
def greeting_card(name, message):
    print("=" * 25)
    print(f"Dear {name},")
    print(message)
    print("=" * 25)
```

```python {7-8}
def greeting_card(name, message):
    print("=" * 25)
    print(f"Dear {name},")
    print(message)
    print("=" * 25)

greeting_card("Alice", "Happy Birthday!")
greeting_card("Bob", "Congratulations!")
```

```python {*}
def greeting_card(name, message):
    print("=" * 25)
    print(f"Dear {name},")
    print(message)
    print("=" * 25)

greeting_card("Alice", "Happy Birthday!")
greeting_card("Bob", "Congratulations!")
```
````


---
layout: quote
---

# How the arguments reach the body

````md magic-move {lines:true}
```python {*|7|1|3}
def greeting_card(name, message):
    print("=" * 25)
    print(f"Dear {name},")
    print(message)
    print("=" * 25)

greeting_card("Alice", "Happy Birthday!")
```

```python {3|4}
def greeting_card(name, message):
    print("=" * 25)
    print(f"Dear Alice,")
    print(message)
    print("=" * 25)

greeting_card("Alice", "Happy Birthday!")
```

```python {4}
def greeting_card(name, message):
    print("=" * 25)
    print(f"Dear Alice,")
    print("Happy Birthday!")
    print("=" * 25)

greeting_card("Alice", "Happy Birthday!")
```

```python {*}
def greeting_card(name, message):
    print("=" * 25)
    print(f"Dear {name},")
    print(message)
    print("=" * 25)

greeting_card("Alice", "Happy Birthday!")
```

````
