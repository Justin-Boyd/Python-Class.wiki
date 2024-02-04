# Step 1

* Create a new Python file in PyCharm.
* Right-click the project you created previously, and select New  Python File. 

# Step 2

* Create an empty list called “classroom”.

```
classroom = []
```

# Step 3

* Create a for loop using the range function to iterate the loop 7 times. 

```
for i in range(7):
```

# Step 4

* Each iteration should append a new empty list to the classroom list seven times.
* Each nested list will represent a separate classroom.
* Note: Doing this means you will be appending an empty list as an item of the classroom list. 

```
    classroom.append([]) 
```

# Step 5

* Create a new for loop in the first loop that will iterate from 1 to 10. 

```
    for students in range(1,11):
```

# Step 6

* In the second loop, populate the nested lists with the iterated range 1-11.
* Outside the loops, print the end result of the populated list.

```
        classroom[i].append(students)

print(classroom)
```

# Final Code

```
"""Lab Objective: Understand how to work with nested lists and for loops together with the range function."""
classroom = []

for i in range(7):
    classroom.append([])
    for students in range(1,11):
        classroom[i].append(students)

print(classroom)

# prevents program from closing upon execution
input("\nPress 'Enter' to exit the program")
```