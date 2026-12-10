---
layout: quote
---

# Rock Paper Scissors: refactored

Organizes Rock Paper Scissors into separate focused functions. Shows why breaking code into functions makes it easier to read, test, and change.


---
layout: quote
zoom: 0.7
---

# The flat version

A working version written as one flat block of code. Notice the comments marking what could become a function:

```python {*|6-7|9-17|23-29}
import random

print("=== Rock Paper Scissors ===")
player = input("Choose rock, paper, or scissors: ").lower()

# This block picks a computer choice — could be a function
computer = random.choice(["rock", "paper", "scissors"])

# This block decides the winner — could be a function
if player == computer:
    winner = "tie"
elif (player == "rock" and computer == "scissors") or \
     (player == "paper" and computer == "rock") or \
     (player == "scissors" and computer == "paper"):
    winner = "player"
else:
    winner = "computer"


print(f"\nYou chose: {player}")
print(f"Computer chose: {computer}")

# This block displays the result — could be a function
if winner == "tie":
    print("It's a tie!")
elif winner == "player":
    print("You win! 🎉")
else:
    print("Computer wins!")
```


---
layout: quote
---

# Flat version: the question

<v-click>

[QUESTION] What would change if you wanted to play 5 rounds? How does the flat version make that harder?

</v-click>


---
layout: quote
---

# The refactored version

Now the same game refactored into focused functions:

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/3c9e6be08b5e?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

Split the game into 3 functions:

<v-clicks>

1. `get_computer_choice()`: picks randomly, returns the choice
2. `determine_winner(player, computer)`: returns "tie", "player", or "computer"
3. `display_result(player, computer, winner)`: prints everything nicely

</v-clicks>

<v-click>

Then write the main game using those 3 functions.

</v-click>

<v-click>

**Notice:** Each function does exactly one thing. This makes each part easy to understand and change.

</v-click>


---
layout: quote
---

# Starting code

```python
import random

# Step 1: get_computer_choice()
# — returns random choice from ["rock", "paper", "scissors"]

# Step 2: determine_winner(player, computer)
# Returns "tie", "player", or "computer"

# Step 3: display_result(player, computer, winner)
# Print both choices and the outcome

# Main game
print("=== Rock Paper Scissors ===\n")
player_choice = input("Choose rock, paper, or scissors: ").lower()
```


---
layout: quote
zoom: 0.7
---

# Solution

````md magic-move {lines:true}
```python {*}
import random
```

```python {3-4}
import random

def get_computer_choice():
    return random.choice(["rock", "paper", "scissors"])
```

```python {6-14}
import random

def get_computer_choice():
    return random.choice(["rock", "paper", "scissors"])

def determine_winner(player, computer):
    if player == computer:
        return "tie"
    elif (player == "rock" and computer == "scissors") or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"
```

```python {16-22}
import random

def get_computer_choice():
    return random.choice(["rock", "paper", "scissors"])

def determine_winner(player, computer):
    if player == computer:
        return "tie"
    elif (player == "rock" and computer == "scissors") or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"

def display_result(winner):
    if winner == "tie":
        print("It's a tie!")
    elif winner == "player":
        print("You win!")
    else:
        print("Computer wins!")
```

```python {24-31}
import random

def get_computer_choice():
    return random.choice(["rock", "paper", "scissors"])

def determine_winner(player, computer):
    if player == computer:
        return "tie"
    elif (player == "rock" and computer == "scissors") or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"

def display_result(winner):
    if winner == "tie":
        print("It's a tie!")
    elif winner == "player":
        print("You win!")
    else:
        print("Computer wins!")

print("=== Rock Paper Scissors ===\n")
player_choice = input("Choose rock, paper, or scissors: ").lower()
computer_choice = get_computer_choice()
winner = determine_winner(player_choice, computer_choice)

print(f"\nYou chose: {player_choice}")
print(f"Computer chose: {computer_choice}")
display_result(winner)
```

```python {*}
import random

def get_computer_choice():
    return random.choice(["rock", "paper", "scissors"])

def determine_winner(player, computer):
    if player == computer:
        return "tie"
    elif (player == "rock" and computer == "scissors") or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"

def display_result(winner):
    if winner == "tie":
        print("It's a tie!")
    elif winner == "player":
        print("You win!")
    else:
        print("Computer wins!")

print("=== Rock Paper Scissors ===\n")
player_choice = input("Choose rock, paper, or scissors: ").lower()
computer_choice = get_computer_choice()
winner = determine_winner(player_choice, computer_choice)

print(f"\nYou chose: {player_choice}")
print(f"Computer chose: {computer_choice}")
display_result(winner)
```
````


---
layout: quote
---

# How determine_winner decides

Say the player picks rock and the computer picks scissors:

````md magic-move {lines:true}
```python {*|11|2}
def determine_winner(player, computer):
    if player == computer:
        return "tie"
    elif (player == "rock" and computer == "scissors") or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"

winner = determine_winner("rock", "scissors")
```

```python {2}
def determine_winner(player, computer):
    if "rock" == "scissors":
        return "tie"
    elif (player == "rock" and computer == "scissors") or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"

winner = determine_winner("rock", "scissors")
```

```python {2|4}
def determine_winner(player, computer):
    if False:
        return "tie"
    elif (player == "rock" and computer == "scissors") or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"

winner = determine_winner("rock", "scissors")
```

```python {4}
def determine_winner(player, computer):
    if False:
        return "tie"
    elif ("rock" == "rock" and "scissors" == "scissors") or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"

winner = determine_winner("rock", "scissors")
```

```python {4}
def determine_winner(player, computer):
    if False:
        return "tie"
    elif (True and True) or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"

winner = determine_winner("rock", "scissors")
```

```python {4|7|11}
def determine_winner(player, computer):
    if False:
        return "tie"
    elif (True) or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"

winner = determine_winner("rock", "scissors")
```

```python {11}
def determine_winner(player, computer):
    if False:
        return "tie"
    elif (True) or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"

winner = "player"
```

```python {*}
def determine_winner(player, computer):
    if player == computer:
        return "tie"
    elif (player == "rock" and computer == "scissors") or \
         (player == "paper" and computer == "rock") or \
         (player == "scissors" and computer == "paper"):
        return "player"
    else:
        return "computer"

winner = determine_winner("rock", "scissors")
```

````


---
layout: quote
---

# Rock Paper Scissors: the question

<v-click>

[QUESTION] How is this better than writing it all in one block?

</v-click>
