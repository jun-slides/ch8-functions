---
layout: quote
---

# Multiple return values

A function can only `return` once per call, but you can return multiple values by packing them together. Let's build up to it.


---
layout: quote
---

# Step 1: return a list

The simplest approach: put the values in a list:

```python {*|4|7|8}
def get_stats(numbers):
    total = sum(numbers)
    average = total / len(numbers)
    return [total, average]

result = get_stats([1, 2, 3, 4, 5])
print(result[0])  # 15   (total)
print(result[1])  # 3.0  (average)
```


---
layout: quote
---

# Step 2: return a tuple

Tuples work the same way, but use commas (no brackets needed):

```python {*|4|7|8}
def get_stats(numbers):
    total = sum(numbers)
    average = total / len(numbers)
    return total, average  # Python packs this into a tuple automatically

result = get_stats([1, 2, 3, 4, 5])
print(result[0])  # 15
print(result[1])  # 3.0
```


---
layout: quote
---

# Step 3: unpack directly

Instead of indexing, unpack the returned tuple straight into named variables:

```python {*|6|7|8}
def get_stats(numbers):
    total = sum(numbers)
    average = total / len(numbers)
    return total, average

my_total, my_average = get_stats([1, 2, 3, 4, 5])
print(my_total)    # 15
print(my_average)  # 3.0
```


---
layout: quote
---

# What happens on the unpacking line

````md magic-move {lines:true}
```python {*|6|2}
def get_stats(numbers):
    total = sum(numbers)
    average = total / len(numbers)
    return total, average

my_total, my_average = get_stats([1, 2, 3, 4, 5])
print(my_total)    # 15
print(my_average)  # 3.0
```

```python {2}
def get_stats(numbers):
    total = sum([1, 2, 3, 4, 5])
    average = total / len(numbers)
    return total, average

my_total, my_average = get_stats([1, 2, 3, 4, 5])
print(my_total)    # 15
print(my_average)  # 3.0
```

```python {2|3}
def get_stats(numbers):
    total = 15
    average = total / len(numbers)
    return total, average

my_total, my_average = get_stats([1, 2, 3, 4, 5])
print(my_total)    # 15
print(my_average)  # 3.0
```

```python {3}
def get_stats(numbers):
    total = 15
    average = 15 / len([1, 2, 3, 4, 5])
    return total, average

my_total, my_average = get_stats([1, 2, 3, 4, 5])
print(my_total)    # 15
print(my_average)  # 3.0
```

```python {3}
def get_stats(numbers):
    total = 15
    average = 15 / 5
    return total, average

my_total, my_average = get_stats([1, 2, 3, 4, 5])
print(my_total)    # 15
print(my_average)  # 3.0
```

```python {3|4}
def get_stats(numbers):
    total = 15
    average = 3.0
    return total, average

my_total, my_average = get_stats([1, 2, 3, 4, 5])
print(my_total)    # 15
print(my_average)  # 3.0
```

```python {4|6}
def get_stats(numbers):
    total = 15
    average = 3.0
    return 15, 3.0

my_total, my_average = get_stats([1, 2, 3, 4, 5])
print(my_total)    # 15
print(my_average)  # 3.0
```

```python {6|7}
def get_stats(numbers):
    total = 15
    average = 3.0
    return 15, 3.0

my_total, my_average = (15, 3.0)
print(my_total)    # 15
print(my_average)  # 3.0
```

```python {7|8}
def get_stats(numbers):
    total = 15
    average = 3.0
    return 15, 3.0

my_total, my_average = (15, 3.0)
print(15)    # 15
print(my_average)  # 3.0
```

```python {8}
def get_stats(numbers):
    total = 15
    average = 3.0
    return 15, 3.0

my_total, my_average = (15, 3.0)
print(15)    # 15
print(3.0)  # 3.0
```

```python {*}
def get_stats(numbers):
    total = sum(numbers)
    average = total / len(numbers)
    return total, average

my_total, my_average = get_stats([1, 2, 3, 4, 5])
print(my_total)    # 15
print(my_average)  # 3.0
```

````


---
layout: quote
---

# The pattern you'll see most often

<v-click>

This is the pattern you'll see most often.

</v-click>

<v-click>

It looks like the function returns two things at once. It's actually returning **one tuple**, and Python unpacks it for you.

</v-click>

<v-click>

[TRY IT] Add a third return value: the maximum number in the list.

</v-click>
