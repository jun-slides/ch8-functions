---
layout: quote
---

# Reeborg's World: practice with a robot

<v-click>

Reeborg's World is a browser-based Python game where you guide a robot through visual puzzles. It's a great way to practise writing and calling functions in a hands-on environment, especially before tackling `return` values.

</v-click>

<v-click>

The robot only knows a small set of built-in commands. When you need something more (like turning right, or jumping a hurdle), you write a function for it. That's the whole point.

</v-click>


---
layout: quote
---

# Reeborg's commands: movement and actions

<v-clicks>

- `move()`: move one step forward in the direction Reeborg is facing
- `turn_left()`: rotate 90° to the left (**there is no** `turn_right()`, **you'll write one!**)
- `take()`: pick up an object at the current position
- `put()`: place an object at the current position

</v-clicks>


---
layout: quote
---

# Reeborg's commands: conditions

Used in `if` and `while`:

<v-clicks>

- `front_is_clear()`: True if no wall directly ahead
- `right_is_clear()`: True if no wall to the right
- `wall_in_front()`: True if there is a wall ahead
- `wall_on_right()`: True if there is a wall to the right
- `at_goal()`: True if Reeborg is at the goal position
- `object_here()`: True if there is an object at the current tile
- `facing_north()`: True if Reeborg is facing upward

</v-clicks>
