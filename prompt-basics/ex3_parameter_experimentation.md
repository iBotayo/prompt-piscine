# Understand how parameters affects output diversity

### 1. Use the same prompt with temperature = 0.2 and then with temperature = 0.9.

#### Prompt: Explain Back-end development in simple terms for beginners.

- ##### Temperature at 0.2

```
Back-end development is the part of building a website or app that users don’t see, but that makes everything work.

Think of a website like a restaurant:

The dining area is the front end (what customers see).

The kitchen is the back end (where the real work happens).

The back end:

Stores data (like user accounts, messages, or orders).

Processes requests (for example, checking if a password is correct).

Applies rules (such as calculating a total price).

Sends results back to the front end.

For example, when you log into a website:

You enter your email and password.

The back end checks the database.

It decides if the details are correct.

It sends a response: success or error.

In short, back-end development is building the hidden system that stores information and makes websites and apps function properly.
```

- ##### Temperature at 0.9

```
Back-end development is the engine room of a website or app.

When you open an app, click a button, log in, or buy something, there’s a hidden system working behind the scenes. That hidden system is the back end.

Think of it like this:

If a website were a bank:

The front end is the ATM screen you touch.

The back end is the secure system inside the bank that checks your balance, verifies your PIN, and updates your account.

You don’t see it, but it’s doing the important work.

Here’s what the back end does in simple terms:

Stores information (like usernames, passwords, posts, products).

Checks and processes requests (Is the password correct? Is the item in stock?).

Makes decisions based on rules (Allow login? Reject payment?).

Sends results back to the front end so users see the outcome.

For example, when you log into a social media app:

You type your email and password.

The back end checks the database.

It decides if the details are correct.

It responds with either “Welcome back!” or “Invalid password.”

Back-end developers build and maintain this hidden system using programming languages like JavaScript (Node.js), Python, or Java, and they work with databases to manage data safely.

In short, back-end development is building the invisible brain that powers websites and apps.
```

### 2. Repeat with different top-p values

- ##### Temperature 0.5

```
Back-end development is the part of building a website or app that works behind the scenes.

When you use a website, you only see buttons, images, and text. But when you click something, another system quietly handles the request. That system is the back end.

Here’s what it does in simple terms:

Stores data — like user accounts, passwords, posts, or products.

Processes actions — such as logging in, sending a message, or placing an order.

Applies rules — for example, checking if a password is correct or if an item is in stock.

Sends results back to the front end so you see the outcome.

Example:

When you log into a website:

You enter your email and password.

The back end checks the database.

It decides if the information is correct.

It sends back a response: access granted or denied.

Back-end developers build this hidden system using programming languages (like JavaScript, Python, or Java) and databases.

In short, back-end development is creating the invisible system that stores information and makes websites and apps work properly.
```

- ##### Temperature 1

```
Back-end development is like building the brain and storage room of a website or app.

When you use an app, you see buttons, pictures, and text — that’s the front end.
But when you click something, there’s a hidden system thinking, checking, and responding. That hidden system is the back end.

Imagine an online store:

You click “Buy Now.”

Something behind the scenes checks:

Is the item in stock?

Is your payment valid?

Where should it be shipped?

Then it saves your order and sends you a confirmation.

All of that happens in the back end.

In simple terms, back-end development involves:

Storing information (users, orders, messages)

Making decisions (approve login, reject payment)

Doing calculations (totals, discounts, taxes)

Keeping data safe (protecting passwords and personal info)

Sending answers back to what the user sees

Back-end developers use programming languages like JavaScript (Node.js), Python, or Java, and they work with databases to manage information.

You can think of it this way:

Frontend = what people see.
Backend = what makes everything actually work.

Without the back end, a website would just be a pretty page with no real functionality.
```

### 3. Record how the style, randomness, and focus of responses change

| Temp | Style                                | Randomness                                | focus                      |
| ---- | ------------------------------------ | ----------------------------------------- | -------------------------- |
| 0.2  | clean structured and straightforward | low randomness and uses predictable words | extremely focused          |
| 0.9  | uses analogy and engaging            | adds creativity                           | adds metaphors             |
| 0.5  | structured and conversational        | uses example like a human                 | focused but with examples  |
| 1    | more expressive with explanation     | most creative and randomness              | still focus but less rigid |
