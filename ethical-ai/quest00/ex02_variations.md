# Modify your palindrome function to:

- Ignore spaces and punctuation
- Be case-insensitive
- Return the position where the string stops being a palindrome

```python

    def is_palindrome(s):
    left, right = 0, len(s) - 1

    while left < right:
        # Skip non-alphanumeric characters from the left
        if not s[left].isalnum():
            left += 1
        # Skip non-alphanumeric characters from the right
        elif not s[right].isalnum():
            right -= 1
        # make sure all characters are in lower case and compare
        else:
            if s[left].lower() != s[right].lower():
                print(f"Not a palindrome! Mismatch at index {left}")
                return left
            left += 1
            right -= 1

    return True

```

# Relect on what AI added that you didn't consider initially

AI help me get the right position where the string stopped being a palindrome because I was removing space and punctuation before checking for the position
