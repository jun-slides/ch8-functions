---
layout: quote
---

# Exercise: Formatted Price Tag

Prints a price tag for a product. The currency symbol and decimal places have sensible defaults so you don't always have to specify them.


---
layout: quote
---

# Instructions

<v-clicks>

1. Define <code>price_tag(item, price, currency="&#36;", decimals=2)</code>.
2. Print a line like: <code>Coffee: &#36;3.50</code>
3. Call it with: only the required arguments, a different currency symbol, and a different number of decimal places.

</v-clicks>


---
layout: quote
---

# Starting code

```python
def price_tag(item, price, currency="$", decimals=2):
    # Print: "<item>: <currency><price>"
    pass

price_tag("Coffee", 3.5)
price_tag("Tea", 2.8, currency="£")
price_tag("Juice", 4, decimals=0)
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
def price_tag(item, price, currency="$", decimals=2):
    print(f"{item}: {currency}{price:.{decimals}f}")
```

```python {4-6}
def price_tag(item, price, currency="$", decimals=2):
    print(f"{item}: {currency}{price:.{decimals}f}")

price_tag("Coffee", 3.5)               # Coffee: $3.50
price_tag("Tea", 2.8, currency="£")    # Tea: £2.80
price_tag("Juice", 4, decimals=0)      # Juice: $4
```

```python {*}
def price_tag(item, price, currency="$", decimals=2):
    print(f"{item}: {currency}{price:.{decimals}f}")

price_tag("Coffee", 3.5)               # Coffee: $3.50
price_tag("Tea", 2.8, currency="£")    # Tea: £2.80
price_tag("Juice", 4, decimals=0)      # Juice: $4
```
````


---
layout: quote
---

# What does :.{decimals}f do?

<v-click>

[QUESTION] What does `:.{decimals}f` do inside the f-string? Can you guess?

</v-click>

````md magic-move {lines:true}
```python {*|4|2}
def price_tag(item, price, currency="$", decimals=2):
    print(f"{item}: {currency}{price:.{decimals}f}")

price_tag("Coffee", 3.5)
```

```python {2}
def price_tag(item, price, currency="$", decimals=2):
    print(f"Coffee: {currency}{price:.{decimals}f}")

price_tag("Coffee", 3.5)
```

```python {2}
def price_tag(item, price, currency="$", decimals=2):
    print(f"Coffee: ${price:.{decimals}f}")

price_tag("Coffee", 3.5)
```

```python {2}
def price_tag(item, price, currency="$", decimals=2):
    print(f"Coffee: ${price:.2f}")

price_tag("Coffee", 3.5)
```

```python {2}
def price_tag(item, price, currency="$", decimals=2):
    print(f"Coffee: $3.50")

price_tag("Coffee", 3.5)
```

```python {*}
def price_tag(item, price, currency="$", decimals=2):
    print(f"{item}: {currency}{price:.{decimals}f}")

price_tag("Coffee", 3.5)
```

````
