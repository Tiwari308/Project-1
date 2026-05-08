1. Functional Decomposition (Using Functions)
def calculate_minutes(age_years):
How to wrap logic into a function
Makes code reusable and easier to test
Separates calculation logic from user interaction


2. Use of Constants
DAYS_IN_YEAR = 365.25
HOURS_IN_DAY = 24
MINUTES_IN_HOUR = 60
Using named constants instead of “magic numbers”
Improves readability and maintainability
Makes future changes safer (change it once, not everywhere)

3. Real‑World Approximation
DAYS_IN_YEAR = 365.25
Accounting for leap years using an average
Understanding that some problems use approximations, not exact values

4. Mathematical Calculations Step by Step
total_days = age_years * DAYS_IN_YEAR
total_hours = total_days * HOURS_IN_DAY
total_minutes = total_hours * MINUTES_IN_HOUR
Breaking calculations into logical steps
Improves clarity and debugging
Shows clean data flow

5. Returning Multiple Values
return round(total_days), round(total_hours), round(total_minutes)
Python allows multiple return values
Tuple unpacking:

6. Rounding Numbers
round(total_minutes)
Handling floating‑point results
Formatting output for user-friendly display

7. Infinite Loop with Exit Condition
while True:
Standard pattern for repeat‑until‑exit programs
User controls when the program ends


8. Exception Handling (Input Validation)
try:
    age = float(input(...))
except ValueError:
Preventing crashes from bad input
Graceful error handling
Very important for user-facing programs

9. User Interaction & Formatting
print(f" - {minutes} minutes old")
f-strings for clean formatting
Clear, readable user output
Interactive command‑line programs


10. Control Flow & Logic
if again != 'y':
    break
    Using conditions to control program flow
Clean exit from loops