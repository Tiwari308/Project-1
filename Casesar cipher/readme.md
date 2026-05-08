1. What this program does (big picture)
This code is a Caesar Cipher implementation.

It encrypts a message by shifting each letter forward by a fixed number.
It decrypts a message by shifting letters backward by the same number.
Letters keep their original case (uppercase/lowercase).
Non-letter characters (spaces, numbers, punctuation) are left unchanged.


2. Core concept you can grab: Caesar Cipher logic
shifted = (ord(char) - base + key) % 26 + base
ord() converts a character to its ASCII number
chr() converts a number back to a character
% 26 keeps shifts inside the alphabet range
Alphabet wraparound (Z → A) is handled automatically




3. Case preservation (important detail)
base = ord('A') if char.isupper() else ord('a')
How to detect letter case using isupper()
How to handle uppercase and lowercase separately
Why using different base values (A vs a) matters



4. Clean separation of logic using functions
def encrypt(message, key):
    ...
    
def decrypt(message, key):
    return encrypt(message, -key)
Decrypting is just encrypting with a negative key
Reusing code instead of duplicating logic
Functions make your code cleaner and easier to maintain



5. Handling user input safely
try:
    key = int(input("Enter a number between 1 and 25: "))
except ValueError:
    print("Invalid key")
Converting input strings to integers
Handling errors using try / except
Preventing crashes due to bad user input


6. Control flow & menus
choice = input(...).strip().lower()
Normalizing user input (strip(), lower())
Branching using if / elif / else
Building simple text-based menus




This code is a great beginner-level project that teaches how text encryption works, how to write clean Python functions, and how to interact with users safely.
