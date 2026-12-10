---
layout: quote
zoom: 0.9
---

# The problem with repeating the same code

Imagine you need to greet people in multiple places in your code:

```python {*|1-4|8-11|15-18}
print("=" * 20)
print("Hello, Alice!")
print("Welcome to the program!")
print("=" * 20)

# ... later ...

print("=" * 20)
print("Hello, Bob!")
print("Welcome to the program!")
print("=" * 20)

# ... and again ...

print("=" * 20)
print("Hello, Charlie!")
print("Welcome to the program!")
print("=" * 20)
```


---
layout: quote
---

# What's the problem here?

<v-click>

[QUESTION] What's the problem here? What if you want to change the separator from `=` to `-`?

</v-click>

<v-click>

Functions let you write the code once and reuse it everywhere.

</v-click>
