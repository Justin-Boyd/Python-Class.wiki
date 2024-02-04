# Step 1

* Create a new Python file in PyCharm.
* Right-click the project you created previously, and select New > Python File.

# Step 2

* Create a variable named "money" and assign it the value 50 (integer).

```
money = 50
```

# Step 3

* Create a second variable named "shopping_cart" which will be an empty list.

```
shopping_cart = []
```

# Step 4

* Create a dictionary with the following values: fruits = {"Apple": 5, "Raspberry": 10, "Lemon": 20}

```
fruits = {"Apple": 5, "Raspberry": 10, "Lemon": 20}
```

# Step 5

* Create an infinite while loop using the True condition. 

```
while True:
```

# Step 6

* Within the loop, create a condition that checks if the amount of money assigned in the previous step is less than or equal to 0.

```
    if money <= 0: 
```

# Step 7

* If it is less than or equal to 0, print a thank you message to the user and break the loop.

```
        print("Thanks for shopping!")
        break
```

# Step 8

* Add an else block to the if condition, and ask the user for a fruit of his choice.
* Note: Use the .title() function at the end of the input to cause it to begin with a capital letter.

```
    else:
        player_choice = input(f"Select a fruit {fruits}: ").title()
```

# Step 9

* In the else block, create a new if statement to check if the user chose a fruit that exists in the dictionary.

```
        if player_choice in fruits:
```

# Step 10

* If the user’s choice is not in the fruits dictionary, print an error message.

```
        else:
            print("Invalid choice.")
```

# Step 11

* Create a third if statement in the user’s choice condition that checks if the user has enough money to buy the fruit.

```
            if money >= fruits[player_choice]:
```

# Step 12

* If the user cannot afford it, print a message telling the user about that.

```
            else:
                print("You don't have enough money to make this purchase.")
```

# Step 13

* If the user can afford the fruit, add it to the shopping list variable.

```
                shopping_cart.append(player_choice)
```

# Step 14

* Decrease the amount of money available to the user in accordance with the purchased fruit's value.

```
                money -= fruits[player_choice]
```

# Step 15

* When a fruit is purchased, print the current state of the shopping list and the amount of money the user has left.

```
                print(f"Shopping cart: {shopping_cart} \nMoney left: {money}")
```

# Step 16

* Right click the file name to bring out the drop down and then click on Run “Filename.”

# Step 17

* Type different inputs to get all the possible outputs of your created program.

# Final Code

```
"""Lab Objective: Understand how to use loops to determine code flow."""

money = 50
shopping_cart = []
fruits = {"Apple": 5, "Raspberry": 10, "Lemon": 20}

while True:
    if money <= 0:
        print("Thanks for shopping!")
        break
    else:
        player_choice = input(f"Select a fruit {fruits}: ").title()
        if player_choice in fruits:
            if money >= fruits[player_choice]:
                shopping_cart.append(player_choice)
                money -= fruits[player_choice]
                print(f"Shopping cart: {shopping_cart} \nMoney left: {money}")
            else:
                print("You don't have enough money to make this purchase.")
        else:
            print("Invalid choice.")

# prevents program from closing upon execution
input("\nPress 'Enter' to exit the program")
```