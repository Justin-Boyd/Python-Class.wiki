# Step 1

* Open PyCharm, click File at the top left, and select New Project. 

# Step 2

* Give the new project a name, and click Create. 

# Step 3

* Create a variable that gets a number from the user to be used as the range function’s upper limit.

```
upper_bound = input("Choose the range upper bound --> ")
```

# Step 4

* Convert the input to an integer. 

```
upper_bound = int(input("Choose the range upper bound --> "))
```

# Step 5

* Create a for loop with the range function, where its starting point is 1, and its upper limit is the input from the user in the previous step.

```
upper_bound = int(input("Choose the range upper bound --> "))

for x in range(1, upper_bound): 
```

# Step 6

* Add a print function in the for loop that prints the result of each iteration. 

```
upper_bound = int(input("Choose the range upper bound --> "))

for x in range(1, upper_bound):
    print("The next number in line is {}".format(x)) 
```

# Final Code

```
"""Lab Objective: Understand how to work with loops and the range function in a script."""

upper_bound = int(input("Choose the range upper bound --> "))

for x in range(1, upper_bound):
    print("The next number in line is {}".format(x))

# prevents program from closing upon execution
input("\nPress 'Enter' to exit the program")
```