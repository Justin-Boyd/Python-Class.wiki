# Step 1

* Create a new Python file in PyCharm by right-clicking the project you created and selecting New > Python File.

# Step 2

* Receive a file path from the user and set it to a variable.

```
path = input("Enter a directory path for the text file:")
```

# Step 3

* Receive a filename from the user and set it to a different variable.

```
filename = input("Enter full filename: ")
```

# Step 4

* Open the file with read permission using the open() function with the path and filename variables.

```
#file structure will differ based on OS
file = open(path+"\\"+filename, "r")
```

# Step 5

* Create a for loop to print each line in the file.

```
for line in file:
    print(line)
```

# Step 6

* Close the file at the end of the loop.

```
file.close()

input(“\n Press ‘Enter’ to exit the program”)
#prevents program from closing upon execution
```

# Final Code

```
path = input("Enter directory path of the song file: ")
filename = input("Enter filename: ")
#file structure will differ based on OS
file = open(path+"\\"+filename, "r")
for line in file:
    print(line)

file.close()

input(“\n Press ‘Enter’ to exit the program”)
#prevents program from closing upon execution
```