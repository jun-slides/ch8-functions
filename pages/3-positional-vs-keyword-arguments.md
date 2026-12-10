---
layout: quote
---

# Positional arguments

Order matters! Arguments match parameters by position:

```python {*|4|5}
def greet_with_name(name, location):
    print(f"Hello {name} from {location}")

greet_with_name("Angela", "London")  # name=Angela, location=London
greet_with_name("London", "Angela")  # name=London, location=Angela (wrong!)
```


---
layout: quote
---

# Keyword arguments

Specify which parameter gets which value:

```python {*|1|2}
greet_with_name(name="Angela", location="London")
greet_with_name(location="London", name="Angela")  # Works correctly!
```

<v-click>

Keyword arguments can be in any order because you're explicitly naming them.

</v-click>
