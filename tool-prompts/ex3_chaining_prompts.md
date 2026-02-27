# 1. Step 1 prompt: Ask for a user's query

**What is the temperature in Abuja?**

```
Right now in Abuja, Nigeria, the temperature is roughly around 33 °C (about 91 °F) under clear or sunny conditions. It can feel hotter during peak afternoon hours — often reaching the mid‑30s °C (around 35‑36 °C) later in the day.
```

# 2. Step 2 prompt: Simulate a call to the weather API.

```python
import requests

# Simulated API parameters
api_key = "YOUR_API_KEY"  # Replace with a real API key
city = "Abuja"
url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric"

# Simulated API call
response = requests.get(url)

# Check if the request was successful
if response.status_code == 200:
    data = response.json()
    temperature = data["main"]["temp"]
    description = data["weather"][0]["description"]
    print(f"The temperature in {city} is {temperature}°C with {description}.")
else:
    print("Failed to fetch weather data")
```

# 3. Step 3 prompt: Format the final answer back to the user.

```
Here’s how you could format the final weather answer for the user, based on the simulated API response:

Weather in Abuja:
🌡️ Temperature: 33.2 °C
☀️ Condition: Clear sky
💧 Humidity: 45%
Feels like: 36 °C

You can also make it more casual if you want:

"Right now in Abuja, it’s 33 °C with clear skies. Feels like 36 °C, and humidity is around 45%."
```

# 4. Document the chained process and output

The preceding prompts uses the previous prompt as base to generate output.
