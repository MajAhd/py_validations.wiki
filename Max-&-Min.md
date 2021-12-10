### max:value

- The field under validation must be less than or equal to a maximum value.Strings and numerics are evaluated in the
  same fashion as the size rule.

### min:value

- The field under validation must have a minimum value. Strings and numerics are evaluated in the same fashion as the
  size rule.

***
```python
data = {
  "age": 23,
}

rules = {
  "age": ["required", "min:18", "max:30"],

}

validate = PyValidation.make(data, rules)

```