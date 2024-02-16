# Step 1

* Create a new Python file in PyCharm by right-clicking the project you created and selecting New > Python File.

# Step 2

* Create a variable to store the following list: [1, 2, "a", [4, 5, "b", 6], [7, [8, "d", 9]]]

```
lst = [1, 2, "a", [4, 5, "b", 6], [7, [8, "d", 9]]]
```

# Step 3

* Create a new function that accepts a parameter.

```
def print_numbers(item_list):
```

# Step 4

* Create a for loop to iterate over the accepted parameter.

```
for item in item_list:
```

# Step 5

* In the loop, check if the iterated item is an integer and print it if it is.

```
if type(item) == int:
    print(item)
```

# Step 6

* Continue the condition and check if the item is on a list. If it is, invoke the function again with the item as the provided parameter.

```
elif type(item) == list:
    print_numbers(item)
```

# Step 7

* Invoke the function to run the program.

```
print_numbers(lst)
```

# Final Code

```
"""Lab Objective: Implement a recursion to print values from a nested list."""
lst = [1, 2, "a", [4, 5, "b", 6], [7, [8, "d", 9]]]

def print_numbers(item_list):
	for item in item_list:
		if type(item) == int:
			print(item)
		elif type(item) == list:
			print_numbers(item)

#print(lst)

print_numbers(lst)

input("\nPress 'Enter' to exit the program")# prevents program from closing upon execution
```