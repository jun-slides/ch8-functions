---
layout: quote
---

# Exercise: Days in a Month

Returns how many days are in a given month.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/20eee75f3cf1?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Starting code

```python
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    # return the number of days for the given month.


month = int(input("Month: "))
days = days_in_month(month)
print(days)
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = month_days[month - 1]
    return days
```

```python {6-8}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = month_days[month - 1]
    return days

month = int(input("Month: "))
days = days_in_month(month)
print(days)
```

```python {*}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = month_days[month - 1]
    return days

month = int(input("Month: "))
days = days_in_month(month)
print(days)
```
````


---
layout: quote
---

# How month_days[month - 1] works

Say the month is `3` (March):

````md magic-move {lines:true}
```python {*|6}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = month_days[month - 1]
    return days

month = int(input("Month: "))
days = days_in_month(month)
print(days)
```

```python {6}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = month_days[month - 1]
    return days

month = int('3')
days = days_in_month(month)
print(days)
```

```python {6|7|3}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = month_days[month - 1]
    return days

month = 3
days = days_in_month(month)
print(days)
```

```python {3}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = month_days[3 - 1]
    return days

month = 3
days = days_in_month(month)
print(days)
```

```python {3}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = month_days[2]
    return days

month = 3
days = days_in_month(month)
print(days)
```

```python {3|4}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = 31
    return days

month = 3
days = days_in_month(month)
print(days)
```

```python {4|7}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = 31
    return 31

month = 3
days = days_in_month(month)
print(days)
```

```python {7|8}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = 31
    return 31

month = 3
days = 31
print(days)
```

```python {8}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = 31
    return 31

month = 3
days = 31
print(31)   # 31
```

```python {*}
def days_in_month(month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    days = month_days[month - 1]
    return days

month = int(input("Month: "))
days = days_in_month(month)
print(days)
```

````


---
layout: quote
---

# Version 2: leap years

Returns how many days are in a given month, accounting for leap years.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/d226ffaf3478?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 0.8
---

# Starting code

```python
def is_leap(year):
    if year % 400 == 0:
        return True
    elif year % 100 == 0:
        return False
    elif year % 4 == 0:
        return True
    else:
        return False


def days_in_month(year, month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    # If month is February (2) and it's a leap year, return 29
    # Otherwise return month_days[month - 1]

year = int(input("Year: "))
month = int(input("Month: "))
days = days_in_month(year, month)
print(days)
```


---
layout: quote
zoom: 0.8
---

# Solution

````md magic-move {lines:true}
```python {*}
def is_leap(year):
    if year % 400 == 0:
        return True
    elif year % 100 == 0:
        return False
    elif year % 4 == 0:
        return True
    else:
        return False
```

```python {11-16}
def is_leap(year):
    if year % 400 == 0:
        return True
    elif year % 100 == 0:
        return False
    elif year % 4 == 0:
        return True
    else:
        return False

def days_in_month(year, month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    if month == 2 and is_leap(year):
        return 29
    else:
        return month_days[month - 1]
```

```python {18-21}
def is_leap(year):
    if year % 400 == 0:
        return True
    elif year % 100 == 0:
        return False
    elif year % 4 == 0:
        return True
    else:
        return False

def days_in_month(year, month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    if month == 2 and is_leap(year):
        return 29
    else:
        return month_days[month - 1]

year = int(input("Year: "))
month = int(input("Month: "))
days = days_in_month(year, month)
print(days)
```

```python {*}
def is_leap(year):
    if year % 400 == 0:
        return True
    elif year % 100 == 0:
        return False
    elif year % 4 == 0:
        return True
    else:
        return False

def days_in_month(year, month):
    month_days = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    if month == 2 and is_leap(year):
        return 29
    else:
        return month_days[month - 1]

year = int(input("Year: "))
month = int(input("Month: "))
days = days_in_month(year, month)
print(days)
```
````


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] Try February 2000 (29 days) vs February 1900 (28 days).

</v-click>

<v-click>

[QUESTION] Why does one function call another? What's the advantage?

</v-click>
