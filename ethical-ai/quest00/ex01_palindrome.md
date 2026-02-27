# Step 1: Do it yourself

- ## Write a pseudocode for a function that checks if a strings is a palindrome

```
    Start
    Accept input string
    Reverse the input string
    if input string is equal to reversed string
        print It is a palindrome
    else
        print It is not a palindrome
    End

```

- ## Python implementation

```python
    # accept input from user via the terminal
    string = input("Enter the value: ")

    # make sure all characters are in lowercase
    cleanString = ''.join(char.lower() for char in string )

    # reverse the string using split with step to move backward
    reversedString = string[::-1]

    # a condition statement to check if inputted value is equal to reversed value
    if ( string == reversedString ):
        print("It is a palindrome")
    else:
        print("It is not a palindrome")

```

# Step 2: Use AI to learn

## What is the time complexity?

    The time complexity is 0(n)

## What edge cases might I miss?

    The edge cases include case sensitivity, non-alphanumeric characters, empty strings and numeric inputs

## Are there better approaches?

    A better option is the Two-Pointer method for memory efficiency when dealing with massive strings

# Step 3: Reflection

## What did you learn from solving it before asking AI?

I learnt how to write python code, receiving input, using the split keyword and the if condition statement

## How is your understanding different now?

I get to understand that I can make it better by using a function

## Could you now write similar functions

    Yes, I can
