### in:foo,bar,...

- The field under validation must be included in the given list of values.

### not_in:foo,bar,...

- The field under validation must not be included in the given list of values.

***
```python
data = {
   "north_america": "usa",
    "europe": "italy",
    "grade": "a",
}

rules = {
  "north_america": ["required", "in:usa,canada"],
  "europe": ["required", "not_in:china,japan"],
  "grade": ["required", "in:a,b"],
}

validate = PyValidations.make(data, rules)

```