---
layout: quote
---

# Reeborg: Hurdle (jump over obstacles)

Reeborg must jump over hurdles to reach the goal. This is where writing a `jump()` function really pays off: once it's defined, each hurdle is just one function call.

<v-click>

[Open Hurdle worlds](https://reeborg.ca/reeborg.html?lang=en&mode=python&menu=worlds%2Fmenus%2Freeborg_intro_en.json&name=Hurdle+1&url=worlds%2Ftutorial_en%2Fhurdle1.json)

</v-click>

<v-click>

[QUESTION] What sequence of moves does it take to jump over a single hurdle? Can you turn that into a function?

</v-click>


---
layout: quote
zoom: 0.8
---

# Hurdle 1 — Fixed number of hurdles

```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()


def jump():
    turn_left()
    move()
    turn_right()
    move()
    turn_right()
    move()
    turn_left()


for i in range(6):
    move()
    jump()
```


---
layout: quote
zoom: 0.8
---

# Hurdle 2 — Unknown number of hurdles

```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()


def jump():
    turn_left()
    move()
    turn_right()
    move()
    turn_right()
    move()
    turn_left()


while not at_goal():
    move()
    jump()
```


---
layout: quote
zoom: 0.8
---

# Hurdle 3 — Variable spacing between hurdles

Now hurdles aren't evenly spaced. Walk until you need to jump.

```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()


def jump():
    turn_left()
    move()
    turn_right()
    move()
    turn_right()
    move()
    turn_left()


def walk():
    while front_is_clear() and wall_on_right():
        move()


while not at_goal():
    walk()
    jump()
```


---
layout: quote
zoom: 0.7
---

# Hurdle 4 — Variable height hurdles

Hurdles can be different heights, so your `jump()` function needs to handle that.

```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()


def walk():
    while front_is_clear() and wall_on_right():
        move()


def jump():
    turn_left()
    walk()
    turn_right()
    move()
    turn_right()
    move()
    walk()
    turn_left()


while not at_goal():
    walk()
    jump()
```
