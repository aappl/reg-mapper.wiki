The best way to show the structure that must be adhered to when creating the Python dictionary to capture a register map is with an example.
Consider the following dictionary definition:

```
# Create a dictionary
my_register_maps_dict = {
  'register_maps': {    # register_maps is a keyword
    'map1': {           # map1 will be used as the name of the register map
      'registers': {    # registers is a keyword
        'register1': {  # register1 will be used as the name of the register
          'description': "The first register.",
          'RW': 'READ_ONLY'
        },
        'register2': {
          'description': "The second register.",
          'RW': 'READ_WRITE'
        }
      }
    }
  }
}
```
