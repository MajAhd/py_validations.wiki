# Welcome to the PyValidation wiki!

### How To use

```python
import pyvalidations as PyValidations

data = {
    "first_name": "Majid"
}

rules = { 
    "first_name": ["required", "string", "max:128"] 
}

PyValidations(data, rules).make()

```

if it has error:

```python
{
  errors: {
     first_name: ["Error Message" , "Error Message"]
  }, 
  failed: true
}
```

Or if it hasn't error :

```python    
{
   errors: {}, 
   failed: false
}
```