---
layout: quote
---

# Creating a function

A **function** is simply a reusable block of code. A loose definition: it's like a variable that holds code rather than data. So you can store code and reuse it anywhere you want.

```python
def greet():
    print("=" * 20)
    print("Hello!")
    print("Welcome to the program!")
    print("=" * 20)
```


---
layout: quote
---

# Key parts of a function

```python {*|1|1|1|1-5}
def greet():
    print("=" * 20)
    print("Hello!")
    print("Welcome to the program!")
    print("=" * 20)
```

<v-clicks>

- `def` starts the function definition
- `greet` is the function name (you choose it)
- `()` holds parameters (empty for now)
- `:` and indentation mark the function body

</v-clicks>


---
layout: quote
---

# Defining vs calling

This just **defines** the function. To use it, you **call** it:

```python {*|7|8|9}
def greet():
    print("=" * 20)
    print("Hello!")
    print("Welcome to the program!")
    print("=" * 20)

greet()  # Call once
greet()  # Call again
greet()  # And again — three calls, one definition
```
