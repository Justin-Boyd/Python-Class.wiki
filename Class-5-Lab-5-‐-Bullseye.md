# Step 1

* Create a new Python file in PyCharm by right-clicking the project you created and selecting New > Python File.

# Step 2

* Import the random module.

```
import random
```

# Step 3

* Define a function that generates a random number.

```
def generate_random():
```

# Step 4

* In the function, save a random integer between 1 and 10 to a variable and have the function return it.

```
number = random.randint(1, 10)
return number
```

# Step 5

* Create another function to be the main function.

```
def main():
```

# Step 6

* The function requests a number from the user and parses it to an integer.

```
guessed_number = int(input("Please select a number between 1 and 10: "))
```

# Step 7

* Invoke the first function and save the random number result to a variable in the function.

```
random_number = generate_random()
```

# Step 8

* Create a condition that checks if the user’s number equals the random number and prints a “successful” message in the function.

```
if guessed_number == random_number:
    print("Successful Guess!")
```

# Step 9

* If the numbers do not match, print an “unsuccessful” message.

```
else:
    print("Unsuccessful Guess!")
```

# Step 10

* Outside of the function, create a condition that runs the program only if the file is executed directly.

```
if __name__ == "__main__":
    main()
```

# Final Code

```
import random

def generate_random():
    number = random.randint(1, 10)
    return number

def main():
    guessed_number = int(input("Please select a number between 1 to 10: "))
    random_number = generate_random()
    if guessed_number == random_number:
        print("Successful Guess!")
    else:
        print("Unsuccessful Guess!")


if __name__ == "__main__":
    main()

input("\nPress 'Enter' to exit the program")# prevents program from closing upon execution
```