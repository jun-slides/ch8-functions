---
layout: quote
---

# Exercise: Three Ways to Call

Practise calling the same function three different ways.


---
layout: quote
---

# Instructions

Given this function:

```python
def post_tweet(username, message, hashtag):
    print(f"@{username}: {message} #{hashtag}")
```

<v-click>

Write three calls that all produce this output:

```text
@alice: Just finished my project! #coding
```

</v-click>


---
layout: quote
---

# Instructions

<v-clicks>

1. One call using only positional arguments
2. One call using only keyword arguments
3. One call mixing both

</v-clicks>


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
def post_tweet(username, message, hashtag):
    print(f"@{username}: {message} #{hashtag}")
```

```python {4-5}
def post_tweet(username, message, hashtag):
    print(f"@{username}: {message} #{hashtag}")

# Positional only
post_tweet("alice", "Just finished my project!", "coding")
```

```python {7-8}
def post_tweet(username, message, hashtag):
    print(f"@{username}: {message} #{hashtag}")

# Positional only
post_tweet("alice", "Just finished my project!", "coding")

# Keyword only
post_tweet(username="alice", message="Just finished my project!", hashtag="coding")
```

```python {10-11}
def post_tweet(username, message, hashtag):
    print(f"@{username}: {message} #{hashtag}")

# Positional only
post_tweet("alice", "Just finished my project!", "coding")

# Keyword only
post_tweet(username="alice", message="Just finished my project!", hashtag="coding")

# Mixed
post_tweet("alice", "Just finished my project!", hashtag="coding")
```

```python {*}
def post_tweet(username, message, hashtag):
    print(f"@{username}: {message} #{hashtag}")

# Positional only
post_tweet("alice", "Just finished my project!", "coding")

# Keyword only
post_tweet(username="alice", message="Just finished my project!", hashtag="coding")

# Mixed
post_tweet("alice", "Just finished my project!", hashtag="coding")
```
````


---
layout: quote
---

# Your turn

<v-click>

[QUESTION] What happens if you pass a keyword argument before a positional one? Try it.

</v-click>
