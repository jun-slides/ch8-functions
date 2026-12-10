---
layout: quote
---

# Reeborg: Maze (find your way out)

Reeborg is placed in a maze and needs to find the exit. The classic approach is the **right-hand rule**: always keep your right hand on the wall and keep walking.

<v-click>

[Open Maze](https://reeborg.ca/reeborg.html?lang=en&mode=python&menu=worlds%2Fmenus%2Freeborg_intro_en.json&name=Maze&url=worlds%2Ftutorial_en%2Fmaze.json)

</v-click>

<v-click>

[QUESTION] Why does following the right-hand wall always lead to the exit? Can you think of a case where it wouldn't work?

</v-click>


---
layout: quote
zoom: 0.8
---

# Maze: solution

```python
def turn_right():
    turn_left()
    turn_left()
    turn_left()


while front_is_clear():
    move()

turn_left()

while not at_goal():
    if right_is_clear():
        turn_right()
        move()
    elif front_is_clear():
        move()
    else:
        turn_left()
```
