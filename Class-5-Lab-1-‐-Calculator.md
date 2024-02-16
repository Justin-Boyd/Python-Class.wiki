# Step 1

* Open PyCharm, click File at the top left, and select New Project...

# Step 2

* Create a new Python file in PyCharm by right-clicking the project you created and selecting New > Python File.

# Step 3

* Request from the user two numbers and an operator.

```
first_num = int(input("Please enter the first number: "))
second_num = int(input("Please enter the second number: "))
operator = input("Please enter one of the following operators: +, -, *, / :")
```

# Step 4

* Define a function that accepts two parameters for addition.

```
def add(num1, num2):
```

# Step 5

* Configure the function to return the result of the addition and its description.

```
description = "{} + {} ".format(num1, num2)
return "The result of {} = {}".format(description, num1 + num2)
```

# Step 6

* Create a similar function to perform a subtraction operation.

```
def sub(num1, num2):
    description = "{} - {} ".format(num1, num2)
    return "The result of {} = {}".format(description, num1 - num2)
```

# Step 7

* Create a similar function to perform a multiplication operation

```
def mult(num1, num2):
    description = "{} * {} ".format(num1, num2)
    return "The result of {} = {}".format(description, num1 * num2)
```

# Step 8

* Create a similar operation to perform a division operation.

```
def div(num1, num2):
    description = "{} / {} ".format(num1, num2)
    return "The result of {} = {}".format(description, num1 / num2)
```

# Step 9

* Create the main function that will handle the execution of the calculation commands and print the result.

```
def calc():
```

# Step 10

* Create a dictionary to connect the selected parameter and the appropriate function.

```
allowed_calculations = {"+": add, "-": sub, "*": mult, "/": div}
```

# Step 11

* In the main function, allow the execution of one of the calculation functions to be performed according to the selected parameter and print the result.

```
result = allowed_calculations[operator](first_num, second_num)
print(result)
```

# Step 12

* Conclude the function's execution from the dictionary with a try block. This is used to capture errors of division by 0 and unallowed parameters.

```
try:
```

# Step 13

* Add an exception to capture unallowed parameters and print an appropriate message.

```
except KeyError:
    print("The parameter doesn't exist.")
```

# Step 14

* Add an exception to capture division by zero and print an appropriate message.

```
except ZeroDivisionError:
    print("Can't divide by 0.")
```

# Step 15

*  Invoke the main method to run the program.

```
calc()
```

# Final Code

```
"""Lab Objective: Create a function to handle calculation operations."""
first_num = int(input("Please enter the first number: "))
second_num = int(input("Please enter the second number: "))
operator = input("Please enter one of the following parameters: +, -, *, / :")

def add(num1, num2):
    description = "{} + {} ".format(num1, num2)
    return "The result of {} = {}".format(description, num1 + num2)

def sub(num1, num2):
    description = "{} - {} ".format(num1, num2)
    return "The result of {} = {}".format(description, num1 - num2)

def mult(num1, num2):
    description = "{} * {} ".format(num1, num2)
    return "The result of {} = {}".format(description, num1 * num2)

def div(num1, num2):
    description = "{} / {} ".format(num1, num2)
    return "The result of {} = {}".format(description, num1 / num2)

def calc():
    allowed_calculations = {"+": add, "-": sub, "*": mult, "/": div}
    try:
            result = allowed_calculations[operator](first_num, second_num)
            print(result)

    except KeyError:
        print("The parameter doesn't exists.")
    except ZeroDivisionError:
        print("Can't divide by 0.")

calc()

# prevents program from closing upon execution
input("\nPress 'Enter' to exit the program")
```