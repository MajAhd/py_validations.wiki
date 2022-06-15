# Welcome to the PyValidations wiki!

### How To use

```python
import pyvalidations as PyValidations

data = {
    "first_name": "Majid"
}

rules = { 
    "first_name": ["required", "string", "max:128"] 
}
# by default return messaged in English  
PyValidations.make(data, rules)

# Set parameter "de" and get error messages in Deutsch language
PyValidations.make(data, rules , "de")

```

if it has error:

```python
{
  "errors": {
     "first_name": ["Error Message" , "Error Message"]
  }, 
  "failed": True
}
```

Or if it hasn't error :

```python    
{
   "errors": {}, 
   "failed": False
}
```