---
layout: quote
---

# Number Guessing Game: refactored

Organizes the Number Guessing Game into separate focused functions. Shows how breaking code into functions makes adding features, like difficulty levels and replay, much cleaner.


---
layout: quote
zoom: 0.62
---

# The flat version

A working version written as one flat block of code. Notice the comments marking what could become a function:

```python {*|11-17|19-36|38-42}
import random

easy = 10
hard = 5

print("Welcome to number guessing game")
print("I (computer) will choose a number between 1 and 100.")
print("you (player) will guess what number it is. ")

while True:
    # This block asks for difficulty — could be a function
    print(f"Type (E)asy for {easy} turns or (H)ard for {hard} turns:")
    difficulty_choice = input("Please select difficulty: ").upper().strip()
    if difficulty_choice == 'E':
        max_attempts = easy
    else:
        max_attempts = hard

    # This block runs the guessing loop — could be a function
    computer = random.randint(1, 100)
    guess = ''
    attempt_num = 1
    while attempt_num <= max_attempts:
        guess = int(input(f"Guess a number: [{attempt_num}/{max_attempts}] "))
        if guess < computer:
            print("Too low")
            attempt_num += 1
        elif guess > computer:
            print("Too high")
            attempt_num += 1
        else:
            print(f"You got it in {attempt_num} attempts 🎉🎉🎉")
            break

    if guess != computer:
        print(f"You lose, the correct answer was {computer}")

    # This block asks to play again — could be a function
    again_choice = input("Do you want to play again? (y/n) ").lower().strip()
    if again_choice != 'y':
        print("Goodbye!")
        break
```


---
layout: quote
---

# Flat version: the question

<v-click>

[QUESTION] What would change if you wanted to add a third difficulty level? How does the flat version make that harder?

</v-click>


---
layout: quote
---

# The refactored version

Now the same game refactored into focused functions:

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/d2f54777b633?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

Split the game into 3 functions:

<v-clicks>

1. `ask_difficulty()`: asks for (E)asy or (H)ard, returns the number of attempts
2. `game_loop(max_attempts)`: picks a random number, runs the guessing loop, tells the player if they win or lose
3. `ask_play_again()`: asks if the player wants another round, returns `True` or `False`

</v-clicks>

<v-click>

Then write the main game loop using those 3 functions.

</v-click>

<v-click>

**Notice:** Each function does exactly one thing. This makes each part easy to understand and change.

</v-click>


---
layout: quote
zoom: 0.8
---

# Starting code

```python
import random

easy = 10
hard = 5

# Step 1: ask_difficulty()
# — asks for (E)asy or (H)ard, returns the number of attempts

# Step 2: game_loop(max_attempts)
# — picks a random number, lets the player guess, prints too high/too low

# Step 3: ask_play_again()
# — asks "play again? (y/n)", returns True if yes

# Main game
print("Welcome to the Number Guessing Game!")
print("I'm thinking of a number between 1 and 100.")

while True:
    max_attempts = ask_difficulty()
    game_loop(max_attempts)
    if not ask_play_again():
        print("Goodbye!")
        break
```


---
layout: quote
---

# Solution (1/3): ask_difficulty

````md magic-move {lines:true}
```python {*}
import random

EASY = 10
HARD = 5
```

```python {6-14}
import random

EASY = 10
HARD = 5

def ask_difficulty():
    """Asks for easy or hard difficulty and returns the number of attempts."""
    print(f"Type (E)asy for {EASY} turns or (H)ard for {HARD} turns:")
    while True:
        choice = input("Please select difficulty: ").upper().strip()
        if choice in ['E', 'H']:
            break
        print("Invalid input — please enter E or H.")
    return EASY if choice == 'E' else HARD
```

```python {*}
import random

EASY = 10
HARD = 5

def ask_difficulty():
    """Asks for easy or hard difficulty and returns the number of attempts."""
    print(f"Type (E)asy for {EASY} turns or (H)ard for {HARD} turns:")
    while True:
        choice = input("Please select difficulty: ").upper().strip()
        if choice in ['E', 'H']:
            break
        print("Invalid input — please enter E or H.")
    return EASY if choice == 'E' else HARD
```
````


---
layout: quote
zoom: 0.9
---

# Solution (2/3): game_loop

```python
def game_loop(max_attempts):
    """Runs one round of the guessing game."""
    computer = random.randint(1, 100)
    attempt_num = 1
    while attempt_num <= max_attempts:
        guess = int(input(f"Guess a number: [{attempt_num}/{max_attempts}] "))
        if guess < computer:
            print("Too low")
            attempt_num += 1
        elif guess > computer:
            print("Too high")
            attempt_num += 1
        else:
            print(f"You got it in {attempt_num} attempts 🎉🎉🎉")
            return
    print(f"You lose, the correct answer was {computer}")
```


---
layout: quote
zoom: 0.9
---

# Solution (3/3): ask_play_again and the main game

````md magic-move {lines:true}
```python {*}
def ask_play_again():
    """Asks to play again and returns True if the user wants to play again."""
    while True:
        choice = input("Do you want to play again? (y/n) ").lower().strip()
        if choice in ['y', 'n']:
            break
        print("Invalid input — please enter y or n.")
    return choice == 'y'
```

```python {10-18}
def ask_play_again():
    """Asks to play again and returns True if the user wants to play again."""
    while True:
        choice = input("Do you want to play again? (y/n) ").lower().strip()
        if choice in ['y', 'n']:
            break
        print("Invalid input — please enter y or n.")
    return choice == 'y'

print("Welcome to the Number Guessing Game!")
print("I'm thinking of a number between 1 and 100.")

while True:
    max_attempts = ask_difficulty()
    game_loop(max_attempts)
    if not ask_play_again():
        print("Goodbye!")
        break
```

```python {*}
def ask_play_again():
    """Asks to play again and returns True if the user wants to play again."""
    while True:
        choice = input("Do you want to play again? (y/n) ").lower().strip()
        if choice in ['y', 'n']:
            break
        print("Invalid input — please enter y or n.")
    return choice == 'y'

print("Welcome to the Number Guessing Game!")
print("I'm thinking of a number between 1 and 100.")

while True:
    max_attempts = ask_difficulty()
    game_loop(max_attempts)
    if not ask_play_again():
        print("Goodbye!")
        break
```
````


---
layout: quote
---

# Number Guessing Game: the question

<v-click>

[QUESTION] How is this better than writing it all in one block?

</v-click>
