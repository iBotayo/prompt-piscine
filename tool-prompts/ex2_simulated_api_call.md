# 1. Create a prompt: "Simulate a weather API response for Paris today."

```
Simulated Weather API Response (Summary)

Location: Paris, France
Current Condition: Drizzle
Temperature: 4°C (39°F)
Today’s Forecast: Cloudy with brief morning showers followed by afternoon rain
High: 11°C
Low: 7°C

⚠️ Weather Alerts:
Yellow warnings in effect for rain-flood and flooding (issued by Météo-France). Moderate impacts possible in vulnerable areas.

If you'd like, I can also format this as a raw JSON API-style response (like what a backend weather service would return)
```

# 2. Define an expected JSON schema

### Expected JSON schema

The output should be in similar JSON format below without extra addition.

```json
{
  "location": "Paris",
  "temperature_celsius": 18,
  "condition": "cloudy"
}
```

### Output:

```json
{
  "location": "Paris",
  "date": "02-18-2026",
  "temperature_celsius": 4,
  "condition": "drizzle"
}
```

# 3. Test the model with different cities and compare outputs.

### Test for Seoul

```json
{
  "location": "Seoul",
  "date": "02-18-2026",
  "temperature_celsius": 3,
  "condition": "partly cloudy"
}
```

### Test for Lagos

```json
{
  "location": "Lagos",
  "date": "02-18-2026",
  "temperature_celsius": 31,
  "condition": "sunny"
}
```

The model is consistent with different cities.
