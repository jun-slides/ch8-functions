---
layout: quote
---

# Reeborg: Home (navigate to the goal)

Reeborg needs to reach its home (the flag). Each level has a different layout. By Home 4, hard-coding every step becomes impractical. That's your sign to define a function.

<v-click>

[Open Home worlds](https://reeborg.ca/reeborg.html?lang=en&mode=python&menu=worlds%2Fmenus%2Freeborg_intro_en.json&name=Home+1&url=worlds%2Ftutorial_en%2Fhome1.json)

</v-click>


---
layout: quote
---

# Home 1 and 2

```python
move()
move()
```


---
layout: quote
---

# Home 3

```python
move()
move()
turn_left()
move()
```


---
layout: quote
zoom: 0.8
---

# Home 4

Home 4 repeats the same L-shaped path 3 times, which is perfect for a function.

```python
def turn_right():
    for i in range(3):
        turn_left()


def walk_L():
    for i in range(3):
        move()

    turn_left()

    for i in range(3):
        move()

    turn_right()


for i in range(3):
    walk_L()
    move()
    turn_right()

walk_L()
```
