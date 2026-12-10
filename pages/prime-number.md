---
layout: quote
---

# Exercise: Is It a Prime Number?

Checks whether a number is prime. A prime number is only divisible by 1 and itself.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/698696acf09b?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Starting code

```python
def prime_checker(number):
    is_prime = True
    # Loop from 2 up to (but not including) number
    # If number is divisible by i with no remainder (number % i == 0):
    #   set is_prime to False
    # After the loop: print the result

n = int(input("Check this number: "))
prime_checker(number=n)
```


---
layout: quote
zoom: 0.9
---

# Solution

````md magic-move {lines:true}
```python {*}
def prime_checker(number):
    is_prime = True
    # technically we only need to go up to int(number ** 0.5)
    # but that discussion is beyond the scope of this python material
    for i in range(2, number):
        if number % i == 0:
            is_prime = False
    return is_prime
```

```python {10-16}
def prime_checker(number):
    is_prime = True
    # technically we only need to go up to int(number ** 0.5)
    # but that discussion is beyond the scope of this python material
    for i in range(2, number):
        if number % i == 0:
            is_prime = False
    return is_prime

number = int(input("Check a number: "))
prime = prime_checker(number)

if prime:
    print(f"{number} is prime")
else:
    print(f"{number} is not prime")
```

```python {*}
def prime_checker(number):
    is_prime = True
    # technically we only need to go up to int(number ** 0.5)
    # but that discussion is beyond the scope of this python material
    for i in range(2, number):
        if number % i == 0:
            is_prime = False
    return is_prime

number = int(input("Check a number: "))
prime = prime_checker(number)

if prime:
    print(f"{number} is prime")
else:
    print(f"{number} is not prime")
```
````


---
layout: quote
---

# Running it with 73

````md magic-move {lines:true}
```python {*|1}
number = int(input("Check a number: "))
prime = prime_checker(number)

if prime:
    print(f"{number} is prime")
else:
    print(f"{number} is not prime")
```

```python {1}
number = int('73')
prime = prime_checker(number)

if prime:
    print(f"{number} is prime")
else:
    print(f"{number} is not prime")
```

```python {1|2}
number = 73
prime = prime_checker(number)

if prime:
    print(f"{number} is prime")
else:
    print(f"{number} is not prime")
```

```python {2}
number = 73
prime = prime_checker(73)

if prime:
    print(f"{number} is prime")
else:
    print(f"{number} is not prime")
```

```python {2|4}
number = 73
prime = True

if prime:
    print(f"{number} is prime")
else:
    print(f"{number} is not prime")
```

```python {4|5}
number = 73
prime = True

if True:
    print(f"{number} is prime")
else:
    print(f"{number} is not prime")
```

```python {5}
number = 73
prime = True

if True:
    print(f"73 is prime")
else:
    print(f"{number} is not prime")
```

```python {5}
number = 73
prime = True

if True:
    print(f"73 is prime")   # 73 is prime
else:
    print(f"{number} is not prime")
```

```python {*}
number = int(input("Check a number: "))
prime = prime_checker(number)

if prime:
    print(f"{number} is prime")
else:
    print(f"{number} is not prime")
```

````


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] Test with 73 (prime) and 75 (not prime).

</v-click>

<v-click>

[MODIFY] Can you make it more efficient? (Hint: you only need to check up to `√number`)

</v-click>


---
layout: quote
---

# Version 2: all the primes up to a number

Printing all the prime numbers between 2 and the given number.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/684fe3422384?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 0.8
---

# Starting code

```python
def is_prime(n):
    prime = True
    for i in range(2, n):
        if n % i == 0:
            prime = False
            break

    return prime

print("Counts and Prints all the prime numbers between 2 and the given number.")

number = int(input("Enter a number: "))


# Create a list to store the prime numbers
# use a for loop to iterate through values between 2 and the given number
    # check if the value is prime, if yes then append to the list

# print the length of the list and also the list
```


---
layout: quote
zoom: 0.8
---

# Solution

````md magic-move {lines:true}
```python {*}
def is_prime(n):
    prime = True
    for i in range(2, n):
        if n % i == 0:
            prime = False
            break

    return prime
```

```python {10-12}
def is_prime(n):
    prime = True
    for i in range(2, n):
        if n % i == 0:
            prime = False
            break

    return prime

print("Counts and Prints all the prime numbers between 2 and the given number.")

number = int(input("Enter a number: "))
```

```python {14-18}
def is_prime(n):
    prime = True
    for i in range(2, n):
        if n % i == 0:
            prime = False
            break

    return prime

print("Counts and Prints all the prime numbers between 2 and the given number.")

number = int(input("Enter a number: "))

primes = []
for i in range(2, number + 1):
    prime = is_prime(i)
    if prime:
        primes.append(i)
```

```python {20-23}
def is_prime(n):
    prime = True
    for i in range(2, n):
        if n % i == 0:
            prime = False
            break

    return prime

print("Counts and Prints all the prime numbers between 2 and the given number.")

number = int(input("Enter a number: "))

primes = []
for i in range(2, number + 1):
    prime = is_prime(i)
    if prime:
        primes.append(i)

print()
print(f"Found {len(primes)} prime numbers between 2 and {number}")
print(f"Below are all the prime numbers between 2 and {number}")
print(primes)
```

```python {*}
def is_prime(n):
    prime = True
    for i in range(2, n):
        if n % i == 0:
            prime = False
            break

    return prime

print("Counts and Prints all the prime numbers between 2 and the given number.")

number = int(input("Enter a number: "))

primes = []
for i in range(2, number + 1):
    prime = is_prime(i)
    if prime:
        primes.append(i)

print()
print(f"Found {len(primes)} prime numbers between 2 and {number}")
print(f"Below are all the prime numbers between 2 and {number}")
print(primes)
```
````
