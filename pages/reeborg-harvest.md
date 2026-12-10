---
layout: quote
---

# Reeborg: Harvest (collect objects)

Reeborg needs to collect all the objects (apples) laid out in a spiral or grid pattern. Each level changes the number of objects per tile, which affects how you pick them up.

<v-click>

[Open Harvest worlds](https://reeborg.ca/reeborg.html?lang=en&mode=python&menu=worlds%2Fmenus%2Freeborg_intro_en.json&name=Harvest+1&url=worlds%2Ftutorial_en%2Fharvest1.json)

</v-click>


---
layout: quote
zoom: 0.7
---

# Harvest 1 — One object per tile

```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()


def walk_around(steps):
    for i in range(4):
        walk = steps - 1 if i == 3 else steps
        for i in range(walk):
            if object_here():
                take()
            move()
        turn_left()


# Navigate to the starting position
move()
move()
turn_left()
move()
move()
turn_right()

for i in range(5, 0, -2):  # 5, 3, 1
    walk_around(i)
    if object_here():
        take()
    move()
```


---
layout: quote
zoom: 0.7
---

# Harvest 2 — Multiple objects per tile

Same pattern, but use `while object_here()` to grab all objects at each tile.

```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()


def walk_around(steps):
    for i in range(4):
        walk = steps - 1 if i == 3 else steps
        for i in range(walk):
            while object_here():
                take()
            move()
        turn_left()


move()
move()
turn_left()
move()
move()
turn_right()

for i in range(5, 0, -2):
    walk_around(i)
    while object_here():
        take()
    move()
```


---
layout: quote
zoom: 0.7
---

# Harvest 3 — Collect and redistribute

Pick up all objects and place exactly one at each tile.

```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()


def walk_around(steps):
    for i in range(4):
        walk = steps - 1 if i == 3 else steps
        for i in range(walk):
            while object_here():
                take()
            put()
            move()
        turn_left()


move()
move()
turn_left()
move()
move()
turn_right()

for i in range(5, 0, -2):
    walk_around(i)
    while object_here():
        take()
    put()
    move()
```
