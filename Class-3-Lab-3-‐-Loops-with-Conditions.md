# Step 1

* Create a new Python file in PyCharm.
* Right-click the project you created previously, and select New > Python File.

# Step 2

* Create a variable to be used as a counter and set its value to zero, since it will be the counter’s starting point.

```
counter = 0
```

# Step 3

* Create a while loop with a condition that checks if the counter’s value is less than 10.

```
while counter < 10:
```

# Step 4

* In the loop, add +1 to the counter with each iteration.

```
    counter += 1
```

# Step 5

* Create an if statement that checks if the counter equals 6.

```
    if counter == 6:
```

# Step 6

* If the counter equals 6, print “Found!” and exit the while loop.

```
        print("Found!")
        break
```

# Step 7

* Right-click the file of the lab and execute the Run ‘File name’

# Step 8

* The result of the following program should appear.

# Step 9

* If the counter does not equal 6, use an else statement to print “Check” and the current value.

```
    else:
        print("Check {}".format(counter))
```

# Final Code

```
"""Lab Purpose:Understand different ways to work with while loops to control the program flow."""

counter = 0

while counter < 10:
    counter += 1
    if counter == 6:
        print("Found!")
        break
    else:
        print("Check {}".format(counter))

# prevents program from closing upon execution
input("\nPress 'Enter' to exit the program")
```