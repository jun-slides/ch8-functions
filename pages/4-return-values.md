---
layout: quote
---

# Returning a value with return

Functions can send a result back using `return`:

```python {*|3|6}
def add(a, b):
    result = a + b
    return result

total = add(5, 3)
print(total)  # 8
```

<v-click>

`return` sends the value back to where the function was called.

</v-click>

<v-click>

After `return`, the function stops. No more code runs inside it.

</v-click>


---
layout: quote
---

# More return examples

```python {*|4|5|7}
def double(number):
    return number * 2

print(double(5))   # 10
print(double(12))  # 24

x = double(7)
print(x)           # 14
```

<v-click>

[TRY IT] Create a `triple` function that returns a number times 3.

</v-click>


---
layout: quote
---

# What happens on x = double(7)

````md magic-move {lines:true}
```python {*|7|2}
def double(number):
    return number * 2

print(double(5))   # 10
print(double(12))  # 24

x = double(7)
print(x)           # 14
```

```python {2}
def double(number):
    return 7 * 2

print(double(5))   # 10
print(double(12))  # 24

x = double(7)
print(x)           # 14
```

```python {2|7}
def double(number):
    return 14

print(double(5))   # 10
print(double(12))  # 24

x = double(7)
print(x)           # 14
```

```python {7|8}
def double(number):
    return 14

print(double(5))   # 10
print(double(12))  # 24

x = 14
print(x)           # 14
```

```python {8}
def double(number):
    return 14

print(double(5))   # 10
print(double(12))  # 24

x = 14
print(14)           # 14
```

```python {*}
def double(number):
    return number * 2

print(double(5))   # 10
print(double(12))  # 24

x = double(7)
print(x)           # 14
```

````


---
layout: quote
---

# Docstring

**Docstrings** document what your function does.

Use triple quotes `"""..."""` right after the function definition.

```python {*|2-3}
def format_name(f_name, l_name):
    """Take a first and last name and format it
    to return the title case version of the name."""
    formatted_f_name = f_name.title()
    formatted_l_name = l_name.title()
    return f"{formatted_f_name} {formatted_l_name}"
```
