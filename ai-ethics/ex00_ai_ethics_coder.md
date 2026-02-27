# Part A: The Critical Distinction

### 1. Write down your honest answers:

##### (a) How have you used AI for coding so far?

I have used AI in coding after several trials on my own without any head way but making sure to have AI explain its working response.

##### (b) Do you ask AI for solutions before trying yourself?

No, rather I mostly make sure to try to solve it myself and when I'm unable to or stuck at a point then I ask AI.

##### (c) Can you explain code you've submitted without AI's help?

Yes, I am able to.

##### (a) What happens if AI was unavailable during an exam or job test?

I will do the test or interview to the best of my knowledge.

### 2. Identify your current pattern: Which learner are you now?

I am a `Learner B` though there are momemts I engage tasks like a `Learner A`

### 3. Write a brief paragragh: Where are you now, and where do you want to be?

Currently, I'm a learner who would most times try to solve problems on my own before employing the use of AI when I'm not getting it and I want to become a learner who is able to ask good questions while solving a problem and uses AI ethically.

# Part B: The Wrong Way vs. The Right Way

### Step 1: Attempt independently

##### (a) Write pseudocode for a palindrome check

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

##### (b) Implement your solution in Python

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

### Step 2: Strategic AI use After you have a working solution, ask AI:

##### (a) What is the time complexity?

The time complexity is 0(n)

##### (b) What edge cases might I miss?

The edge cases include case sensitivity, non-alphanumeric characters, empty strings and numeric inputs

##### (c) Are there better approaches?

A better option is the Two-Pointer method for memory efficiency when dealing with massive strings

### Step 3: Reflection

##### (a) What did you learn by struggling first?

I learnt how to write python code, receiving input, using the split keyword and the if condition statement

##### (b) How is your understanding different than if you'd just asked for the solution?

I get to understand that I can make it better by using a function

##### (c) Can you now implement similar functions (reverse a string, find duplicates) without AI?

Yes, I can

##### (d) What mental model did you build?

I now have a mentality that I can solve problems on my own with AI as learning amplifier.

# Part C: Testing Your Understanding

### Without using AI, complete these variations:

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

# Part D: The Fairness Contract

### 1. I will use AI when:

- After I've attempted a problem for at least 20 minutes.
- To understand why my solution works/doesn't.
- To explore alternatives after I have a working solution

### 2. I will NOT use AI when:

- I haven't tried the problem myself.
- I'm taking an assessment or test.
- I need to build fundamentals.

### 3. I know I'm using AI fairly when:

- I can explain my code withut looking at AI's response.
- I could solve similar problems without AI.
- I feel more confident in my abilities.

```
Sign: Omitogun Oluwatobi Omotayo
Date: 11-Feb-2026
```

# Part E: Real-World Scenario Analysis

### 1. Interview: "Explain how you'd implement a caching system." If you always relied on AI, can you answer?

No, I will be clueless

### 2. Production bug at 2 AM: AI is unavailable. Can you debug code you don't fully understand?

No, I won't be able to debug unless I fully understand the code.

### 3. New tech with litle documentation: If you never learned to read docs and experiment, what happens?

I will search for video articles that explains the concept.

### Write a paragraph: How does using AI fairly now prepare you for these scenarios?

I have learnt to attempt the problem by myself, read documentation which gives me an understanding of the problem before I ask AI

# Part F: Building Irrepaceable Skills

### Rate yourself 1–5 and write an improvement plan for your lowest area:

| Skill                                | Rating | Improvement Plan                                          |
| ------------------------------------ | ------ | --------------------------------------------------------- |
| Problem Decomposition                | 3/5    | making sure to understand the problem                     |
| Systems Thinking                     | 3/5    | try to read documentatioin                                |
| Critical Evaluation                  | 3/5    | find better ways to approach the problem                  |
| Debugging Mindset                    | 3/5    | read through the code for error                           |
| Conceptual Understanding (the "why") | 3/5    | read documentation and articles that explain the concepts |

### Action plan: 3 specific actions this week to improve it without outsourcing thinking to AI.

- Read documentations
- Patiently go through the code
- Check for videos that explains similar concepts
