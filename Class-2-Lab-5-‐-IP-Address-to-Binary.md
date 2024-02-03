# Task 1

* Click on File from the top menu and select New File. Verify the displayed workspace is /home/student/workspace, type main.py as the file name, and click OK.

# Task 2

```
input_ip = input("Enter ip >> ")
```

# Task 3

```
ip_segments = input_ip.split(".")
```

# Task 4

```
if len(ip_segments) != 4:
    print("Illegal IPv4 address.")
    quit()
```

# Task 5

```
if len(ip_segments) != 4:
    print("Illegal IPv4 address.")
    quit()

ip_as_binary = []
```

# Task 6

```
for octet in ip_segments:
    num = int(octet)
    bin_num = bin(num)
```

# Task 7

```
for octet in ip_segments:
    num = int(octet)
    bin_num = bin(num)
    ip_as_binary.append(bin_num[2:])
```

# Task 8

```
for octet in ip_segments:
    num = int(octet)
    bin_num = bin(num)
    ip_as_binary.append(bin_num[2:])

print(".".join(ip_as_binary))
```

# Task 9

```
for octet in ip_segments:
    num = int(octet)
    bin_num = bin(num)[2:]

    # Example using str.zfill
    ip_as_binary.append(bin_num.zfill(8))

    # Example using str.rjust
    ip_as_binary.append(bin_num.rjust(8, "0"))

    # Example using while
    while len(bin_num) < 8:
       bin_num = "0" + bin_num
    ip_as_binary.append(bin_num)

print(".".join(ip_as_binary))
```