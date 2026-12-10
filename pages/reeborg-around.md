---
layout: quote
---

# Reeborg: Around (navigate around an obstacle)

Navigate Reeborg around a square obstacle and back to the start. The levels get progressively more general: a hard-coded solution won't survive past Around 1.

<v-click>

[Open Around worlds](https://reeborg.ca/reeborg.html?lang=en&mode=python&menu=worlds%2Fmenus%2Freeborg_intro_en.json&name=Around+1&url=worlds%2Ftutorial_en%2Faround1.json)

</v-click>


---
layout: quote
---

# Around 1 — Hard coded

Works only for this specific square layout.

```python
for i in range(4):
    for i in range(9):
        move()
    turn_left()
```


---
layout: quote
---

# Around 1 — General solution

Works for any shape. Drop a marker, walk forward, and follow the wall until you return to the marker.

```python
put()

if front_is_clear():
    move()
else:
    turn_left()
    move()

while not object_here():
    if front_is_clear():
        move()
    else:
        turn_left()
```


---
layout: quote
---

# Around 1 — With apples (hard coded)

Same concept but pick up objects along the way.

```python
for i in range(4):
    for i in range(9):
        if object_here():
            take()
        move()
    turn_left()
```


---
layout: quote
---

# Around 1 — With apples (general)

```python
move()

while not at_goal():
    if object_here():
        take()

    if front_is_clear():
        move()
    else:
        turn_left()
```


---
layout: quote
zoom: 0.8
---

# Around 2 and 3 — Wall following

These levels have irregular shapes, so hard-coding is no longer practical. Use the wall-following strategy: hug the right wall and keep moving.

```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()

put()

if not front_is_clear():
    turn_left()

move()

while not object_here():
    if wall_on_right() and front_is_clear():
        move()
    elif front_is_clear() and right_is_clear():
        turn_right()
        move()
    elif wall_on_right() and wall_in_front():
        turn_left()
```


---
layout: quote
zoom: 0.8
---

# Around 4

Same wall-following strategy. It handles any starting orientation.

```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()

put()

while not front_is_clear():
    turn_left()

move()

while not object_here():
    if wall_on_right() and front_is_clear():
        move()
    elif front_is_clear() and right_is_clear():
        turn_right()
        move()
    elif wall_on_right() and wall_in_front():
        turn_left()
```
