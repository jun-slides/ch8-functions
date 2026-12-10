---
layout: quote
---

# Project: Caesar Cipher

Encrypt and decrypt messages using the Caesar Cipher!

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/f57390e15d7c?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# What is the Caesar Cipher?

Named after Julius Caesar, it encrypts messages by shifting letters. With a shift of 3:

<v-clicks>

- A → D
- B → E
- Z → C (wraps around!)

</v-clicks>


---
layout: quote
---

# The alphabet list

```python
alphabet = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
            'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']
```


---
layout: quote
---

# Finding letter position

```python
letter = "c"
position = alphabet.index(letter)  # Returns 2
```


---
layout: quote
---

# Starting code

```python
alphabet = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
            'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']

# Create your encrypt and decrypt functions here!



direction = input("Type 'encode' to encrypt, type 'decode' to decrypt:\n")
text = input("Type your message:\n").lower()
shift = int(input("Type the shift number:\n"))
```


---
layout: quote
zoom: 0.7
---

# Solution

````md magic-move {lines:true}
```python {*}
alphabet = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
            'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']
```

```python {4-18}
alphabet = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
            'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']

def caesar(text, shift, direction):
    result = ""

    if direction == "decode":
        shift *= -1  # Reverse the shift for decoding

    for letter in text:
        if letter in alphabet:
            position = alphabet.index(letter)
            new_position = (position + shift) % 26
            result += alphabet[new_position]
        else:
            result += letter  # Keep spaces and symbols

    print(f"Result: {result}")
```

```python {20-32}
alphabet = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
            'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']

def caesar(text, shift, direction):
    result = ""

    if direction == "decode":
        shift *= -1  # Reverse the shift for decoding

    for letter in text:
        if letter in alphabet:
            position = alphabet.index(letter)
            new_position = (position + shift) % 26
            result += alphabet[new_position]
        else:
            result += letter  # Keep spaces and symbols

    print(f"Result: {result}")

# Main program loop
should_continue = True
while should_continue:
    direction = input("Type 'encode' to encrypt, 'decode' to decrypt:\n")
    text = input("Type your message:\n").lower()
    shift = int(input("Type the shift number:\n"))

    caesar(text, shift, direction)

    restart = input("Type 'yes' to go again. Otherwise type 'no'.\n")
    if restart == "no":
        should_continue = False
        print("Goodbye!")
```

```python {*}
alphabet = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
            'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']

def caesar(text, shift, direction):
    result = ""

    if direction == "decode":
        shift *= -1  # Reverse the shift for decoding

    for letter in text:
        if letter in alphabet:
            position = alphabet.index(letter)
            new_position = (position + shift) % 26
            result += alphabet[new_position]
        else:
            result += letter  # Keep spaces and symbols

    print(f"Result: {result}")

# Main program loop
should_continue = True
while should_continue:
    direction = input("Type 'encode' to encrypt, 'decode' to decrypt:\n")
    text = input("Type your message:\n").lower()
    shift = int(input("Type the shift number:\n"))

    caesar(text, shift, direction)

    restart = input("Type 'yes' to go again. Otherwise type 'no'.\n")
    if restart == "no":
        should_continue = False
        print("Goodbye!")
```
````


---
layout: quote
---

# How the wrap-around works

Shift the letter `x` by 3. It has to wrap past `z` back to `a`:

````md magic-move {lines:true}
```python {*|4}
letter = "x"
shift = 3

position = alphabet.index(letter)
new_position = (position + shift) % 26
result = alphabet[new_position]
```

```python {4|5}
letter = "x"
shift = 3

position = 23
new_position = (position + shift) % 26
result = alphabet[new_position]
```

```python {5}
letter = "x"
shift = 3

position = 23
new_position = (23 + 3) % 26
result = alphabet[new_position]
```

```python {5}
letter = "x"
shift = 3

position = 23
new_position = 26 % 26
result = alphabet[new_position]
```

```python {5|6}
letter = "x"
shift = 3

position = 23
new_position = 0
result = alphabet[new_position]
```

```python {6}
letter = "x"
shift = 3

position = 23
new_position = 0
result = alphabet[0]
```

```python {6}
letter = "x"
shift = 3

position = 23
new_position = 0
result = 'a'
```

```python {*}
letter = "x"
shift = 3

position = alphabet.index(letter)
new_position = (position + shift) % 26
result = alphabet[new_position]
```

````
