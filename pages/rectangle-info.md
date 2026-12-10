---
layout: quote
---

# Exercise: Rectangle Info

Takes the width and height of a rectangle, and prints the area and perimeter.


---
layout: quote
---

# Instructions

<v-clicks>

1. Define `describe_rectangle(width, height)`.
2. Inside the function, calculate the area and perimeter.
3. Print a sentence describing both, e.g. <code>"A 4m x 6m rectangle: area = 24m², perimeter = 20m."</code>
4. Call it with at least two different sizes.

</v-clicks>


---
layout: quote
---

# Starting code

```python
def describe_rectangle(width, height):
    # Calculate area and perimeter
    # Print the results
    pass

describe_rectangle(4, 6)
describe_rectangle(10, 3)
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
def describe_rectangle(width, height):
    area = width * height
    perimeter = 2 * (width + height)
    print(f"A {width}m x {height}m rectangle: area = {area}m\u00b2, perimeter = {perimeter}m.")
```

```python {6-7}
def describe_rectangle(width, height):
    area = width * height
    perimeter = 2 * (width + height)
    print(f"A {width}m x {height}m rectangle: area = {area}m\u00b2, perimeter = {perimeter}m.")

describe_rectangle(4, 6)
describe_rectangle(10, 3)
```

```python {*}
def describe_rectangle(width, height):
    area = width * height
    perimeter = 2 * (width + height)
    print(f"A {width}m x {height}m rectangle: area = {area}m\u00b2, perimeter = {perimeter}m.")

describe_rectangle(4, 6)
describe_rectangle(10, 3)
```
````


---
layout: quote
---

# How the values flow through

Call it with `4` and `6`:

````md magic-move {lines:true}
```python {*|6|2}
def describe_rectangle(width, height):
    area = width * height
    perimeter = 2 * (width + height)
    print(f"A {width}m x {height}m rectangle: area = {area}m\u00b2, perimeter = {perimeter}m.")

describe_rectangle(4, 6)
```

```python {2}
def describe_rectangle(width, height):
    area = 4 * 6
    perimeter = 2 * (width + height)
    print(f"A {width}m x {height}m rectangle: area = {area}m\u00b2, perimeter = {perimeter}m.")

describe_rectangle(4, 6)
```

```python {2|3}
def describe_rectangle(width, height):
    area = 24
    perimeter = 2 * (width + height)
    print(f"A {width}m x {height}m rectangle: area = {area}m\u00b2, perimeter = {perimeter}m.")

describe_rectangle(4, 6)
```

```python {3}
def describe_rectangle(width, height):
    area = 24
    perimeter = 2 * (4 + 6)
    print(f"A {width}m x {height}m rectangle: area = {area}m\u00b2, perimeter = {perimeter}m.")

describe_rectangle(4, 6)
```

```python {3}
def describe_rectangle(width, height):
    area = 24
    perimeter = 2 * 10
    print(f"A {width}m x {height}m rectangle: area = {area}m\u00b2, perimeter = {perimeter}m.")

describe_rectangle(4, 6)
```

```python {3|4}
def describe_rectangle(width, height):
    area = 24
    perimeter = 20
    print(f"A {width}m x {height}m rectangle: area = {area}m\u00b2, perimeter = {perimeter}m.")

describe_rectangle(4, 6)
```

```python {4}
def describe_rectangle(width, height):
    area = 24
    perimeter = 20
    print(f"A 4m x 6m rectangle: area = {area}m\u00b2, perimeter = {perimeter}m.")

describe_rectangle(4, 6)
```

```python {4}
def describe_rectangle(width, height):
    area = 24
    perimeter = 20
    print(f"A 4m x 6m rectangle: area = 24m\u00b2, perimeter = {perimeter}m.")

describe_rectangle(4, 6)
```

```python {4}
def describe_rectangle(width, height):
    area = 24
    perimeter = 20
    print(f"A 4m x 6m rectangle: area = 24m\u00b2, perimeter = 20m.")

describe_rectangle(4, 6)
```

```python {*}
def describe_rectangle(width, height):
    area = width * height
    perimeter = 2 * (width + height)
    print(f"A {width}m x {height}m rectangle: area = {area}m\u00b2, perimeter = {perimeter}m.")

describe_rectangle(4, 6)
```

````


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] Try a square. What's special about a square's perimeter formula?

</v-click>
