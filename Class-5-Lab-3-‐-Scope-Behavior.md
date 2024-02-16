# Step 1

* Create a new Python file in PyCharm by right-clicking the project you created and selecting New > Python File.

# Step 2

* Declare two different global variables.

```
global_var = 5
changed_global_var = 20
```

# Step 3

* Define a simple function.

```
def local_change():
```

# Step 4

* Within the function, change the value of the first variable and print it.

```
global_var = 10
print("inside function global_var's value: ", global_var)
```

# Step 5

* Within the function, declare the second variable as global.

```
global changed_global_var
```

# Step 6

* Within the function, change the value of the second variable and print it.

```
changed_global_var += 5
print("inside function changed_global_var's value: ", changed_global_var)
```

# Step 7

* Invoke the function.

```
local_change()
```

# Step 8

* Print the values of both functions after their invocation.

```
print("outside function global_var's value: ", global_var)
print("outside function changed_global_var's value: ", changed_global_var)
```

# Final Code

```
global_var = 5
changed_global_var = 20

def local_change():
    global_var = 10
    print("inside function global_var's value: ", global_var)
    global changed_global_var
    changed_global_var += 5
    print("inside function changed_global_var's value: ", changed_global_var)

local_change()
print("outside function global_var's value: ", global_var)
print("outside function changed_global_var's value: ", changed_global_var)

# prevents program from closing upon execution
input("\nPress 'Enter' to exit the program")
```