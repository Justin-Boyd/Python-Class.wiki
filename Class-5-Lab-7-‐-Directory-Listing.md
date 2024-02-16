# Step 1

* Create a new Python file in PyCharm by right-clicking the project you created and selecting New > Python File.

# Step 2

* Import the os and sys modules.

```
import os
import sys
```

# Step 3

* Create a variable to act as a separator between the output: <----->

```
line = "<------------------------------------------------------>"
```

# Step 4

* Create a variable to store the system’s type and print it.

```
ystem = sys.platform
print("You are using {}".format(system))
```

# Step 5

* Create a variable to store user input of a directory path.

```
root_folder = input("Enter folder: ")
```

# Step 6

* Create a function that accepts a parameter that will be a directory path. The function will be dedicated to handling the mapping operation.

```
def mapper(path):
```

# Step 7

* Create a loop to iterate over the directory’s content in the function.

```
for item in os.listdir(path):
```

# Step 8

* Create a variable to store the full path of an iterated item.

```
full_path = r"{}\{}".format(path, item)
```

# Step 9

* Create a condition to check if the full path leads to a file.

```
if os.path.isfile(full_path):
```

# Step 10

* If the path leads to a file, create a variable to save the file’s size and print it.

```
size = os.stat(full_path).st_size
print("Found {} -> weighs {} bytes.".format(full_path, size))

```

# Step 11

* Create a condition to check if the full path leads to a directory.

```
elif os.path.isdir(full_path):
```

# Step 12

* If the path leads to a directory, print a message stating the program is entering the directory and invoke the function recursively.

```
print("{}\nEntering folder {}\n{}".format(line, item, line)) 
mapper(full_path)
```

# Step 13

* If the path leads to anything but a directory or a file, print a message stating the object is unknown.

```
else:
    print("Unknown.")
```

# Step 14

* Place the code in the function within a try block and catch a potential exception.

```
try:
except Exception as error:
    print(error)
```

# Step 15

* Invoke the mapping function.

```
mapper(root_folder)
```

# Final Code

```
"""Lab Objective: Implement recursion with various functions of the OS library."""
import os
import sys

# A variable used for formatting.
line = "<----------------------------------------------------------->"
system = sys.platform
print("You are using {}".format(system))
root_folder = input("Enter folder: ")

# Prints files and their size found recursively in a specified path
# Includes formatting for easier understanding of the program.
def mapper(path):
    try:
        # iteration over the files and directories of the path.
        for item in os.listdir(path):
            full_path = r"{}\{}".format(path, item)
            # Check the type of the item, prints files or enter into directories recursively.
            if os.path.isfile(full_path):
                size = os.stat(full_path).st_size
                print("Found {} -> weighs {} bytes.".format(full_path, size))
            elif os.path.isdir(full_path):
                print("{}\nEntering folder {}\n{}".format(line, item, line))
                mapper(full_path)
            else:
                print("Unknown.")

    except Exception as error:
        print(error)


mapper(root_folder)

input("\nPress 'Enter' to exit the program")# prevents program from closing upon execution
```