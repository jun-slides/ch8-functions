---
layout: quote
---

# Scope

The **scope** of a variable describes where it is accessible within our code. In Python there are two types of scope: **local** and **global**.

```python {*|1|4|5|8}
enemies = 1    # global variable

def increase_enemies():
    enemies = 2  # local variable
    print(f"Enemies inside function: {enemies}")

increase_enemies()
print(f"enemies outside function: {enemies}")
```


---
layout: quote
---

# Two different enemies variables

````md magic-move {lines:true}
```python {*|7|4|5}
enemies = 1    # global variable

def increase_enemies():
    enemies = 2  # local variable
    print(f"Enemies inside function: {enemies}")

increase_enemies()
print(f"enemies outside function: {enemies}")
```

```python {5|8}
enemies = 1    # global variable

def increase_enemies():
    enemies = 2  # local variable
    print(f"Enemies inside function: 2")

increase_enemies()
print(f"enemies outside function: {enemies}")
```

```python {8}
enemies = 1    # global variable

def increase_enemies():
    enemies = 2  # local variable
    print(f"Enemies inside function: 2")

increase_enemies()
print(f"enemies outside function: 1")
```

```python {*}
enemies = 1    # global variable

def increase_enemies():
    enemies = 2  # local variable
    print(f"Enemies inside function: {enemies}")

increase_enemies()
print(f"enemies outside function: {enemies}")
```

````


---
layout: quote
---

# Local scope

Variables created inside a function have local scope. They only exist inside that function, and they cannot be accessed outside the function.

```python {*|2|5|8}
def calculate():
    result = 10 * 5  # 'result' only exists inside this function
    print(f"Result inside the function {result}")

calculate()

# ERROR! 'result' doesn't exist out here
print(f"Result outside the function {result}")
```


---
layout: quote
---

# Global scope

Variables created outside functions are **global**, accessible everywhere:

```python {*|1|4|6}
player_name = "Alice"  # Global variable

def greet_player():
    print(f"Welcome, {player_name}!")  # Can read global

greet_player()
```


---
layout: quote
---

# Block scope

There is no block scope in Python. Variables created inside other blocks (`if` statements, `for` loops, `while` loops) don't get local scope.

```python {*|2|4}
if 3 > 2:
    variable = 10

print(variable)    # works completely fine.
```


---
layout: quote
---

# Block scope: full example

```python {*|4-5|7}
game_level = 3
enemies = ['Skeleton', 'Zombie', 'Alien']

if game_level < 5:
    new_enemy = enemies[0]

print(new_enemy)    # works as long as the condition game_level < 5 is True
```


---
layout: quote
---

# But inside a function, it's local

This will not work. Now the `new_enemy` variable lives inside a function's local scope.

```python {*|4-6|8}
game_level = 3
enemies = ['Skeleton', 'Zombie', 'Alien']

def create_enemy():
    if game_level < 5:
        new_enemy = enemies[0]

print(new_enemy)    # now this is an error
```


---
layout: quote
---

# Modify a global variable

Use the `global` keyword and type the name of the variable that you want to change. Modifying a global variable is not a recommended practice. It can produce unexpected errors.

```python {*|5-6|10-11}
enemies = 1  # global variable


def increase_enemies():
    global enemies
    enemies = 2  # changes the global variable
    print(f"Enemies inside function: {enemies}")


increase_enemies()
print(f"enemies outside function: {enemies}")
```


---
layout: quote
---

# Better: pass a value in, return the new value

It's better to pass a value into a function and get the updated value as returned.

```python {*|5-7|10-11}
enemies = 1  # global variable


def increase_enemies(enemy):
    enemy += 1
    print(f"Enemies inside function: {enemy}")
    return enemy


enemies = increase_enemies(enemies)
print(f"enemies outside function: {enemies}")
```
