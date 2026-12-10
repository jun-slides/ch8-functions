---
layout: quote
---

# Exercise: Unit Converters

A set of small, focused conversion functions. Each takes a value and returns the converted result.


---
layout: quote
---

# Instructions

Write three functions:

<v-clicks>

1. `celsius_to_fahrenheit(c)`: formula `(c × 9/5) + 32`
2. `hours_to_minutes(hours)`: returns total minutes
3. `percentage(number, percent)`: returns the percentage amount

</v-clicks>

<v-click>

Test each one with a few values.

</v-click>


---
layout: quote
---

# Starting code

```python
def celsius_to_fahrenheit(c):
    pass

def hours_to_minutes(hours):
    pass

def percentage(number, percent):
    pass

# Test
print(celsius_to_fahrenheit(0))    # 32.0
print(celsius_to_fahrenheit(100))  # 212.0
print(hours_to_minutes(2.5))       # 150.0
print(percentage(200, 15))         # 30.0
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
def celsius_to_fahrenheit(c):
    return (c * 9 / 5) + 32
```

```python {4-5}
def celsius_to_fahrenheit(c):
    return (c * 9 / 5) + 32

def hours_to_minutes(hours):
    return hours * 60
```

```python {7-8}
def celsius_to_fahrenheit(c):
    return (c * 9 / 5) + 32

def hours_to_minutes(hours):
    return hours * 60

def percentage(number, percent):
    return (number * percent) / 100
```

```python {10-14}
def celsius_to_fahrenheit(c):
    return (c * 9 / 5) + 32

def hours_to_minutes(hours):
    return hours * 60

def percentage(number, percent):
    return (number * percent) / 100

# Test
print(celsius_to_fahrenheit(0))    # 32.0
print(celsius_to_fahrenheit(100))  # 212.0
print(hours_to_minutes(2.5))       # 150.0
print(percentage(200, 15))         # 30.0
```

```python {*}
def celsius_to_fahrenheit(c):
    return (c * 9 / 5) + 32

def hours_to_minutes(hours):
    return hours * 60

def percentage(number, percent):
    return (number * percent) / 100

# Test
print(celsius_to_fahrenheit(0))    # 32.0
print(celsius_to_fahrenheit(100))  # 212.0
print(hours_to_minutes(2.5))       # 150.0
print(percentage(200, 15))         # 30.0
```
````


---
layout: quote
---

# How celsius_to_fahrenheit(100) works

````md magic-move {lines:true}
```python {*|4|2}
def celsius_to_fahrenheit(c):
    return (c * 9 / 5) + 32

print(celsius_to_fahrenheit(100))  # 212.0
```

```python {2}
def celsius_to_fahrenheit(c):
    return (100 * 9 / 5) + 32

print(celsius_to_fahrenheit(100))  # 212.0
```

```python {2}
def celsius_to_fahrenheit(c):
    return (900 / 5) + 32

print(celsius_to_fahrenheit(100))  # 212.0
```

```python {2}
def celsius_to_fahrenheit(c):
    return (180.0) + 32

print(celsius_to_fahrenheit(100))  # 212.0
```

```python {2|4}
def celsius_to_fahrenheit(c):
    return 212.0

print(celsius_to_fahrenheit(100))  # 212.0
```

```python {4}
def celsius_to_fahrenheit(c):
    return 212.0

print(212.0)  # 212.0
```

```python {*}
def celsius_to_fahrenheit(c):
    return (c * 9 / 5) + 32

print(celsius_to_fahrenheit(100))  # 212.0
```

````


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] What is 37°C in Fahrenheit? (Normal body temperature.)

</v-click>

<v-click>

[MODIFY] Write a `fahrenheit_to_celsius(f)` function using the reverse formula: `(f - 32) × 5/9`.

</v-click>
