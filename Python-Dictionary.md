# Example
The best way to show the structure that must be adhered to when creating the Python dictionary to capture a register map is with an example.
Consider the following dictionary definition:

```python
# Create a dictionary
my_register_maps_dict = {
    'register_maps': {    # register_maps is a keyword
        'map1': {           # map1 will be used as the name of the register map
            "width": 32,    # width is a keyword
            'registers': {    # registers is a keyword
                'register1': {  # register1 will be used as the name of the register
                    'description': "The first register.",   # description is a keyword
                    'RW': 'READ_ONLY',                      # RW is a keyword
                    'bits': {                               # bits is a keyword
                        'bit1': {                             # bit1 will be used as the name of the bit
                            'description': "The first bit.",    # description is a keyword
                            'start_bit': 0,                     # start_bit is a keyword
                            'width': 3
                        }
                    }
                }
            }
        }
    }
}
```

At the top level of the dictionary, the keyword `register_maps` must be used. This key must contain another dictionary, with each key being the name of a register map.

Each register map must then contain another dictionary, with each key being the name of a register.

With this example in mind, below is a list of all the defined key words that can be used with each object in the dictionary.

### Register Maps
Register maps contain a dictionary of registers. The key of each object will be used as the register map name. They have the following attributes.
##### Width
The width in bits of each register contained in this register map.
##### Registers
A set of register objects.

### Registers
Registers contain bits. The key of each object will be used as the register name. They can have the following attributes.
##### Name
The name of the register.
##### Description
A description of the data in the register.
##### RW
Read and write. Defines the access writes of the register.
##### Bits
The bits attribute contains a set of bits.

### Bits
The bits attribute contains a set of bits. The key of each object will be used as the bit name. Bits can have the following attributes.
##### Description
A description of the bit.
##### Start bit
The bit index where this set of bits begins.
##### Width
The number of bits in this set.
