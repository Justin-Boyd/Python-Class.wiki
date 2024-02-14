# Code

```
import socket, string

def main():
    ascii_table = string.printable
    secret = input("Enter encrypted message >> ")
    decrypted = ""
    while True:
        initial_decrypted = decrypted
        for char in ascii_table:
            encrypted = get_encrypted_message(decrypted + char)
            if secret.startswith(encrypted):
                print("Decrypted character: " + char) # note
                decrypted += char
            if encrypted == secret:
                print("Decrypted answer: " + decrypted) # note
                return
        if initial_decrypted == decrypted:
            print("Unable to decrypt using ASCII brute-force.")
            return


def get_encrypted_message(txt):
    my_socket = socket.socket()
    server_details = ('127.0.0.1', 1334)
    my_socket.connect(server_details)
    print(my_socket.recv(1024).decode())
    my_socket.send(txt.encode())
    encrypted = my_socket.recv(1024).decode()
    my_socket.close()
    return encrypted


if __name__ == "__main__":
    main()
```