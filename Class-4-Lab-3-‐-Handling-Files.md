# Task 1: Write Error

## Step 1

* Create a new Python file in PyCharm by right-clicking the project you created and selecting New > Python File.

## Step 2

* Create a with() statement to open a text file in read mode with a variable.

```
with open("text.txt", "r") as text:
```

## Step 3

* Write any text in the opened file.

```
    text.write("Test")
```

## Step 4

* Put the code in a try block.

```
try:
```

## Step 5

* Create an exception block to handle the error and print an error message explaining that an open file cannot be written to in read mode.

```
except Exception:
    print("Unsupported Operation, cannot write in read mode.")
```

## Final Code

```
try:
    with open("text.txt", "r") as text:
        text.write("Test")

except Exception:
    print("Unsupported Operation, cannot write in read mode.")
```

# Task 2: Handling Files

## Step 1

* Create a new Python file in PyCharm by right-clicking the project you created and selecting New > Python File.

## Step 2

* Open a non-existent file in append mode and set it to a variable. Note that using append to open a file will create a file if it doesn't exist.

```
file = open("file.txt", "a")
```

## Step 3

* Add an infinite while loop to take user input and set it to a variable.

```
while True:
    message = input("Enter text! ('Exit' to exit): ")
```

## Step 4

* If the user input is exit, the loop will end.
* Note: Make sure the user input is in lowercase letters.

```
    if message.lower() == "exit":
        break
```

## Step 5

*  If the input is not exit, write the input to the file and move to the next line.

```
    else:
        file.write(message + "\n")
```

## Step 6

* Once the loop is done running, use the close() method to close the file.

```
file.close()
```

## Step 7

* Put your code in a try block

```
try:
```

## Step 8

* Add an except block after the try block to handle any unexpected errors while opening the file.

```
except:
    print("An error occurred while trying to open the file.")
```

## Step 9

* Run the code by right-clicking it and selecting Run '[Python file name]'.

## Step 10

* Input several lines of text and exit the script. In the Project Files list in PyCharm, find the newly created file.txt, open it, and confirm that the text input during the script's execution is present in the file.


## Final Code

```
try:
    file = open("file.txt", "a")
    while True:
        message = input("Enter text! ('Exit' to exit): ")
        if message.lower() == "exit":
            break
        else:
            file.write(message + "\n")
    file.close()

except:
    print("An error occurred while trying to open the file.")
```