1. Dictionary usage (key → value mapping)
emoji_map_fun = {
    "love": "❤️",
    "happy": "😊",
    "code": "🧑‍💻",
    "tea": "☕",
    "music": "🎶",
    "food": "🍕"
}
How dictionaries work
How to map words to emojis
Fast lookups using .get


2. Taking user input
message = input("Enter your message: ")
How to accept input from users
Making the program interactive

3. Splitting text into words
for word in message.split():
.split() breaks a sentence into words using spaces
Looping over each word individually

Cleaning words (lowercase & punctuation)
cleaned = word.lower().strip(".,!?")
.lower() makes matchingcase-insensitive
.strip() removes punctuation at the start or end

5. Safe dictionary lookup
emoji = emoji_map_fun.get(cleaned, "")

.get() avoids errors if a key doesn’t exist
Returns an empty string instead of crashing

6. Conditional logic
if emoji:    updated_words.append(f"{word} {emoji}")else:    updated_words.append(word)
How to make decisions (if / else)
Append modified or original words to a list

7. Building output efficiently
Pythonupdated_message = " ".join(updated_words)
Joining lists into a sentence
Why building the message outside the loop is correct

Clean final output
Pythonprint("\nEnhanced message:\n")print(updated_message)
Formatting output for readability
Using newline characters (\n)