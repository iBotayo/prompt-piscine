# 1. Choose an unstructured text

- **Segun Aladese, age 25, lives in Abeokuta and works as a software engineer.**

# 2. Create a template prompt:

- Extract the following fields from the text: Name, Age, Location, Occupation. Return the output in JSON format.

```JSON
{
  "Name": "Segun Aladese",
  "Age": 25,
  "Location": "Abeokuta",
  "Occupation": "Software Engineer"
}
```

# 3. Validate the output and ensre consistency across multiple inputs

### (a) Inputs

1. Kareem Sunday, age 28, lives in Lagos and works as a doctor.
2. Florence Ojo, age 30, lives in Abuja and works as a marketer.
3. Chibuzor Nwankwo, age 42, lives in Anambra and works as a banker.
4. Musa Danfodio, age 36, lives in Kastina and works as a soldier.
5. James Stone, age 39, lives in London and works as a product developer.

### (b) Output

```JSON
[
  {
    "Name": "Kareem Sunday",
    "Age": 28,
    "Location": "Lagos",
    "Occupation": "Doctor"
  },
  {
    "Name": "Florence Ojo",
    "Age": 30,
    "Location": "Abuja",
    "Occupation": "Marketer"
  },
  {
    "Name": "Chibuzor Nwankwo",
    "Age": 42,
    "Location": "Anambra",
    "Occupation": "Banker"
  },
  {
    "Name": "Musa Danfodio",
    "Age": 36,
    "Location": "Kastina",
    "Occupation": "Soldier"
  },
  {
    "Name": "James Stone",
    "Age": 39,
    "Location": "London",
    "Occupation": "Product Developer"
  }
]

```

**There is consistency across multiple inputs**
