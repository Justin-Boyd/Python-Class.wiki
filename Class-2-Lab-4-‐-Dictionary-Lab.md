# Step 1: Create a dictionary named ProtocolsDict that will hold the following keys and values: {FTP: 21, DNS: 53, LDAP: 389, MySQL: 3306}

```
ProtocolsDict = {'FTP':'21', 'DNS':'53', 'LDAP':'389', 'MySQL':'3306'}
```

# Step 2: Create a variable named question that will ask the user for the name of a service using the input() function.

```
question = input("For which protocol would you like to know the port number?")
```

# Step 3: Create a condition to check if the value in the question variable exists in the dictionary. It should be checked against the dictionary's key list.

```
if question in ProtocolsDict.keys():
```

# Step 4: Select a value from the dictionary with the question variable as a key

```
if question in ProtocolsDict.keys():
    answer = ProtocolsDict[question]
```

# Step 5: Print a message displaying the port associated with the selected service.

```
if question in ProtocolsDict.keys():
    answer = ProtocolsDict[question]
    print("The port number for protocol " + question + " is " + answer + "!")
```

# Step 6: Finally, if the condition is not met, print a message stating that the protocol cannot be found.

```
else:
    print("The protocol can't be found")
```

# Final Code

```
# explains the purpose of the script
print("This program will display the port number of a given protocol\n")

ProtocolsDict = {'FTP': '21', 'DNS': '53', 'LDAP': '389', 'MySQL': '3306'}

question = input("For which protocol would you like to know the port number? ")

if question in ProtocolsDict.keys():
    answer = ProtocolsDict[question]
    print("The port number for protocol " + question + " is " + answer + "!")

else:
    print("The protocol can't be found")

# prevents program from closing upon execution
input("\nPress 'Enter' to exit the program")
```