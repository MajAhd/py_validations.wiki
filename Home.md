# Welcome to the PyValidation wiki!

### How To use

```
data = {
    "first_name": "Majid"
}

rules = { 
    "first_name": ["required", "string", "max:128"] 
}
```

PyValidation(data, rules).make()

if it has error:
```
{
  errors: {
     name: ["Error Message" , "Error Message"]
  }, 
  failed: true
}
```
Or if it hasn't error :
```    
{
   errors: {}, 
   failed: false
}
```