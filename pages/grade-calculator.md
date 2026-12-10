---
layout: quote
---

# Exercise: Grade Calculator

Uses a function and if/elif logic to return a letter grade based on a score.


---
layout: quote
---

# Instructions

<v-clicks>

1. Create `get_letter_grade(score)`: returns "A", "B", "C", "D", or "F"
2. Loop through a list of scores and print grade + message for each

</v-clicks>


---
layout: quote
---

# Expected output

```text
=== Grade Report ===

Score: 85  →  B
Score: 92  →  A
Score: 78  →  C
Score: 65  →  D
Score: 95  →  A
Score: 55  →  F
```


---
layout: quote
---

# Starting code

```python
# Step 1: Define get_letter_grade(score)
# 90+: A, 80+: B, 70+: C, 60+: D, else: F
if score >= 90:
elif score >= 80:
elif score >= 70:
elif score >= 60:
else:

# Step 2: iterate through the scores and get their grades
print("=== Grade Report ===\n")
scores = [85, 92, 78, 65, 95, 55]
```


---
layout: quote
zoom: 0.8
---

# Solution

````md magic-move {lines:true}
```python {*}
def get_letter_grade(score):
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    return grade
```

```python {15-20}
def get_letter_grade(score):
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    return grade

print("=== Grade Report ===\n")
scores = [85, 92, 78, 65, 95, 55]

for score in scores:
    grade = get_letter_grade(score)
    print(f"Score: {score}  →  {grade}")
```

```python {*}
def get_letter_grade(score):
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    return grade

print("=== Grade Report ===\n")
scores = [85, 92, 78, 65, 95, 55]

for score in scores:
    grade = get_letter_grade(score)
    print(f"Score: {score}  →  {grade}")
```
````


---
layout: quote
---

# How a score of 85 becomes a B

````md magic-move {lines:true}
```python {*|15|2}
def get_letter_grade(score):
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    return grade

print(get_letter_grade(85))
```

```python {2}
def get_letter_grade(score):
    if 85 >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    return grade

print(get_letter_grade(85))
```

```python {2|4}
def get_letter_grade(score):
    if False:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    return grade

print(get_letter_grade(85))
```

```python {4}
def get_letter_grade(score):
    if False:
        grade = "A"
    elif 85 >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    return grade

print(get_letter_grade(85))
```

```python {4|5|13}
def get_letter_grade(score):
    if False:
        grade = "A"
    elif True:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    return grade

print(get_letter_grade(85))
```

```python {13|15}
def get_letter_grade(score):
    if False:
        grade = "A"
    elif True:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    return "B"

print(get_letter_grade(85))
```

```python {15}
def get_letter_grade(score):
    if False:
        grade = "A"
    elif True:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    return "B"

print("B")
```

```python {*}
def get_letter_grade(score):
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    return grade

print(get_letter_grade(85))
```

````


---
layout: quote
---

# Your turn

<v-click>

[MODIFY] Add a function `get_class_average(scores)` that returns the average score.

</v-click>
