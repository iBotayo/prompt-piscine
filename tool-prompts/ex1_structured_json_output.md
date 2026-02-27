# 1. Write a prompt that asks for unstructured information

**List three mineral resources and one country they can be found.**

```
Here are three mineral resources and a country where each can be found:

1. Gold – South Africa

2. Crude Oil – Nigeria

3. Diamond – Botswana

If you’d like, I can also explain what each mineral is used for.
```

# 2. Rewrite the prompt to enforce structured JSON output

**Return the output in JSON format: [{mineral_resource: string, country: string}]**

```json
[
  { "mineral_resource": "Gold", "country": "South Africa" },
  { "mineral_resource": "Crude Oil", "country": "Nigeria" },
  { "mineral_resource": "Diamond", "country": "Botswana" }
]
```

# 3. Test with multiple inputs and verify the JSON stays valid.

### Test 1

```json
[
  { "mineral_resource": "Copper", "country": "Chile" },
  { "mineral_resource": "Bauxite", "country": "Australia" },
  { "mineral_resource": "Iron Ore", "country": "Brazil" },
  { "mineral_resource": "Uranium", "country": "Kazakhstan" },
  { "mineral_resource": "Lithium", "country": "Argentina" }
]
```

### Test 2

```json
[
  { "mineral_resource": "Coal", "country": "China" },
  { "mineral_resource": "Tin", "country": "Indonesia" },
  { "mineral_resource": "Platinum", "country": "South Africa" },
  { "mineral_resource": "Nickel", "country": "Philippines" },
  {
    "mineral_resource": "Cobalt",
    "country": "Democratic Republic of the Congo"
  },
  { "mineral_resource": "Manganese", "country": "Gabon" }
]
```

The JSON stayed valid after testing it.
