# Task 1

* Click on File from the top menu and select New File. Verify the displayed workspace is /home/student/workspace, type main.py as the file name, and click OK.

# Task 2

```
text = 'A,B,C,D,E,F'
```

# Task 3

```
print(text[0:5])
```

# Task 4

```
print(text[0::2])

# or

print(text[::2])
```

# Task 5

```
text = text.replace('A','1')
```

# Task 6

```
text += ",7"

# or

text = text + ",7"
```

# Task 7

```
text_list = text.split(',')
```

# Task 8

```
print("-".join(text_list))
```

# Task 9

```
age = int(input('Insert age please >>'))
if age >= 21:
    print("You can start celebrating in clubs")
```

# Task 10

```
age = int(input('Insert age please >>'))
if age >= 21:
    print("You can start celebrating in clubs")
else:
    print("Keep your mind on your studies")
```

# Task 11

```
age = int(input('Insert age please >>'))
if age >= 21:
    print("You can start celebrating in clubs")
elif age >= 16:
    print("You can start your driving lessons")
else:
    print("Keep your mind on your studies")
```

# Task 12

```
user_name = input("Insert user name >>")
user_pass = input("Insert user password >>")
if user_name == 'Admin' and user_pass == 'Pa$$w0rd':
    print("Login Succeeded")
else:
    print("Login Failed")
```

# Task 13

```
digits = input("Insert digits only >>")
if digits.isdigit() and len(digits) > 7:
    print("Check Passed")
else:
    print("Check Failed")
```