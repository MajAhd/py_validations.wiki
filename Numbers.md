### numeric

- The field under validation must be numeric.

### digits:value

- The field under validation must be numeric and must have an exact length of value.

***

```python
data = {
  "month": 30,
  "year": 2020,
}

rules = {
  "month": ["required", "numeric"],
  "year": ["required", "digits:4"],
}

validate = PyValidations.make(data, rules)

```