1. User Input Handling
input("Enter your name: ").strip()
Using input() to collect data from users
Using .strip() to remove extra spaces (good practice)

2. String Formatting (f-strings)
f"{emoji} {name} | {profession}
How to embed variables directly into strings
Cleaner and more readable than + concatenation

3. Conditional Logic
if style == "1":
elif style == "2":
elif style == "3":
Handling multiple choices
Branching logic based on user selection

4. Functions
def generate_bio(style):
Encapsulating logic in functions
Returning dynamic values
Keeping main code clean and reusable

5. Strings & Formatting Tricks
emoji * 3
"*" * 50
textwrap.dedent(bio)
String repetition
Decorative output
Formatting multiline text nicely

6. File Handling
with open(filename, "w", encoding="utf-8") as f:
    f.write(bio)
Creating and writing to files
Using with for safe file management
Supporting emojis with UTF‑8 encoding


This code teaches how to build a practical, interactive Python CLI tool using core Python fundamentals.