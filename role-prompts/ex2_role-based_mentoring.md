# Provide a simple piece of code (e.g., a python function with a bug)

```python
    string = input("Enter the value: ")

    cleanString = ''.join(char.lower() for char in string if char.isalnum)

    reversedString = cleanString[::-1]

    if ( cleanString == reversedString ):
        print("It is a palindrome")
    else:
        print("It is not a palindrome")
```

# Prompt the model: "Act as a mentor reviewing this code. Provide corrections and explain improvements."

Alright — I’m going to review this like a mentor doing a real code review. 👨🏾‍💻
I’ll point out:

- ❌ What needs fixing

- ⚠️ What could be improved

- ✅ What you did well

- 🚀 How to level it up

**✅ First: Corrected Version**

```python
user_input = input("Enter the value: ")

clean_string = ''.join(char.lower() for char in user_input if char.isalnum())

if clean_string == clean_string[::-1]:
    print("It is a palindrome")
else:
    print("It is not a palindrome")
```

**🔍 Code Review (Mentor Feedback)**
❌ **1. Bug:** `char.isalnum` Missing Parentheses

Your code:

```python
if char.isalnum
```

Problem:

- `isalnum` is a method

- You forgot to call it

Correct:

```python
if char.isalnum()
```

Without `()`, Python treats it as a function object, which is always truthy — so it doesn’t actually filter characters.

🔎 **Lesson:** Always call string methods with parentheses.

# Review the response and check if the role influences feedback style.

Yes, it did because it explained every changes made and gave an advice on what to improve on.
