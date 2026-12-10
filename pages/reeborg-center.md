---
layout: quote
---

# Reeborg: Center (find the middle)

Place an object in the exact center of a grid. Reeborg needs to measure the width (and height) by walking to the end and counting steps, then walk back halfway.

<v-click>

[Open Center worlds](https://reeborg.ca/reeborg.html?lang=en&mode=python&menu=worlds%2Fmenus%2Freeborg_intro_en.json&name=Center+1&url=worlds%2Ftutorial_en%2Fcenter1.json)

</v-click>

<v-click>

[QUESTION] How would you find the midpoint of a row without knowing its length in advance?

</v-click>


---
layout: quote
---

# Center 1

Count the steps to the wall, turn around, and walk back half of them.

```python
steps = 0

while front_is_clear():
    move()
    steps += 1

turn_left()
turn_left()

for i in range(steps // 2):
    move()

put()
```


---
layout: quote
zoom: 0.8
---

# Center 2

Two-dimensional: measure both width and height first.

```python
xsteps = 0
ysteps = 0

while front_is_clear():
    move()
    xsteps += 1

turn_left()

while front_is_clear():
    move()
    ysteps += 1

turn_left()

for i in range(xsteps // 2):
    move()

turn_left()

for i in range(ysteps // 2):
    move()

put()
```
