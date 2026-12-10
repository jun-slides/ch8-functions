---
layout: quote
---

# Exercise: Paint Calculator

Calculates how many cans of paint you need to cover a wall. 1 can covers 5 square metres. Round up, because you can't buy half a can.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/8428cb39461e?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-click>

You are painting a wall. The instructions on the paint can says that **1 can of paint can cover 5 square meters** of wall. Given a random height and width of wall, calculate how many cans of paint you'll need to buy.

</v-click>

<v-click>

number of cans = (wall height x wall width) ÷ coverage per can.

</v-click>

<v-click>

e.g. Height = 2, Width = 4, Coverage = 5

```text
number of cans = (2 * 4) / 5
               = 1.6
```

</v-click>

<v-click>

But because you can't buy 0.6 of a can of paint, the result should be **rounded up to 2** cans.

</v-click>


---
layout: quote
---

# Example

### Example input

```text
3
9
```

### Example output

```text
You'll need 6 cans of paint.
```


---
layout: quote
---

# Starting code

```python
import math

# Step 1: Define paint_calc(height, width, cover)
# Tip: math.ceil() rounds up
def paint_calc(height, width, cover):
    pass

# Step 2: Test it
height = float(input("Wall height (m): "))
width = float(input("Wall width (m): "))
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
import math

def paint_calc(height, width, cover):
    num_cans = (height * width) / cover
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy
```

```python {8-11}
import math

def paint_calc(height, width, cover):
    num_cans = (height * width) / cover
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy

height = float(input("Wall height (m): "))
width  = float(input("Wall width (m): "))
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {*}
import math

def paint_calc(height, width, cover):
    num_cans = (height * width) / cover
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy

height = float(input("Wall height (m): "))
width  = float(input("Wall width (m): "))
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```
````


---
layout: quote
---

# Paint calculator with a 3 x 9 wall

````md magic-move {lines:true}
```python {*|8}
import math

def paint_calc(height, width, cover):
    num_cans = (height * width) / cover
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy

height = float(input("Wall height (m): "))
width  = float(input("Wall width (m): "))
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {8}
import math

def paint_calc(height, width, cover):
    num_cans = (height * width) / cover
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy

height = float('3')
width  = float(input("Wall width (m): "))
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {8|9}
import math

def paint_calc(height, width, cover):
    num_cans = (height * width) / cover
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy

height = 3.0
width  = float(input("Wall width (m): "))
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {9}
import math

def paint_calc(height, width, cover):
    num_cans = (height * width) / cover
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy

height = 3.0
width  = float('9')
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {9|10|4}
import math

def paint_calc(height, width, cover):
    num_cans = (height * width) / cover
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy

height = 3.0
width  = 9.0
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {4}
import math

def paint_calc(height, width, cover):
    num_cans = (3.0 * 9.0) / 5
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy

height = 3.0
width  = 9.0
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {4}
import math

def paint_calc(height, width, cover):
    num_cans = 27.0 / 5
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy

height = 3.0
width  = 9.0
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {4|5}
import math

def paint_calc(height, width, cover):
    num_cans = 5.4
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy

height = 3.0
width  = 9.0
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {5}
import math

def paint_calc(height, width, cover):
    num_cans = 5.4
    cans_to_buy = math.ceil(5.4)
    return cans_to_buy

height = 3.0
width  = 9.0
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {5|6}
import math

def paint_calc(height, width, cover):
    num_cans = 5.4
    cans_to_buy = 6
    return cans_to_buy

height = 3.0
width  = 9.0
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {6|10}
import math

def paint_calc(height, width, cover):
    num_cans = 5.4
    cans_to_buy = 6
    return 6

height = 3.0
width  = 9.0
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

```python {10|11}
import math

def paint_calc(height, width, cover):
    num_cans = 5.4
    cans_to_buy = 6
    return 6

height = 3.0
width  = 9.0
cans = 6
print(f"You'll need {cans} cans of paint.")
```

```python {11}
import math

def paint_calc(height, width, cover):
    num_cans = 5.4
    cans_to_buy = 6
    return 6

height = 3.0
width  = 9.0
cans = 6
print(f"You'll need 6 cans of paint.")
```

```python {*}
import math

def paint_calc(height, width, cover):
    num_cans = (height * width) / cover
    cans_to_buy = math.ceil(num_cans)
    return cans_to_buy

height = float(input("Wall height (m): "))
width  = float(input("Wall width (m): "))
cans = paint_calc(height, width, cover=5)
print(f"You'll need {cans} cans of paint.")
```

````


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] A wall 3m high × 9m wide. How many cans?

</v-click>

<v-click>

(Answer: 6)

</v-click>
