1️⃣ What the code does (high-level)
This program:
Takes a group of people
Asks for everyone’s name
Takes a total bill amount
Splits the bill equally
Prints how much each person owes
In short: a simple bill‑splitting program


 1. Input validation using try / except
 def get_float(prompt):
    while True:
        try:
            return float(input(prompt))
        except ValueError:
            print("❌ Please enter a valid number.")
 How to handle user mistakes
try catches errors (like typing letters instead of numbers)
The while True loop keeps asking until valid input is given

 2. Using functions to reuse code
 def get_float(prompt):
 Makes your code cleaner
Avoids repeating logic
Makes debugging easier

 3. Working with lists
 names = []
...
names.append(name)
Understanding how to store multiple values
Managing a list of user inputs
Iterating over a list later

4. Using for loops
for i in range(num_people):
Looping a fixed number of times
Looping directly over list elements
Clean iteration styles

5. String formatting (f-strings)
print(f"{name} owes {share} rupees")
More readable than older formatting
Easy to insert variables into text

6. Basic math and rounding
share = round(total_bill / num_people, 2)
Division
Rounding to 2 decimal places
Practical money calculations

7. User-friendly output formatting
print("\n" + "*" *40)
Making outputs easier to read
Using string repetition
Adding visual separators
