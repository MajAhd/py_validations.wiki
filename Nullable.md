### nullable

- The field under validation may be null.

***
```python

data = {
  "name": "",
  "number": "a2",
}
rules = {
  "name": ["nullable", "alpha"],
  "number": ["nullable", "numeric"],
}

validate = PyValidations.make(data, rules)

```
name passed because is empty but number return error because not null and wrong number.

```python
{
  "failed": True,
  "errors": {
    'number_2': ['The number_2 must be a number.']
  }
}
```