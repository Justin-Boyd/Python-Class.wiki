# Step 1

* Create a new Python file in PyCharm by right clicking the project you created and selecting New > Python File.

# Step 2

* Create a new class named Car. 

```
class Car: 
```

# Step 3

* Define the initialization method of the class, which should include the parameters: self, color, windows_number, and price.

```
def __init__(self, color, windows_number, price): 
```

# Step 4

* In the method, assign the data passed by the parameters to the self variable.

```
self.color = color
self.windows_number = windows_number
self.price = price 
```

# Step 5

* Outside the class, create a new class object and pass the required parameters to it.

```
car1 = Car("Red", 4, 100000)
```

# Step 6

* Create another object of the Car class.

```
car2 = Car("Blue", 2, 300500) 
```

# Step 7

* Print the color of the first Car object. 

```
print(car1.color)
```

# Step 8

* Print the price of the second Car object. 

```
print(car2.price)
```

# Final Code

```
"""Lab Objective: Implement OOP by creating a class and various objects."""
class Car:
   def __init__(self, color, windows_number, price):
      self.color = color
      self.windows_number = windows_number
      self.price = price


car1 = Car("Red", 4, 100000)
car2 = Car("Blue", 2, 300500)

print(car1.color)
print(car2.price)

input("\nPress 'Enter' to exit the program")# prevents program from closing upon execution
```