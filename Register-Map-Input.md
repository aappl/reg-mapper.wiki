# Introduction
There are a number of different files types that can be used to capture a register map. These will all be converted into a python class inside reg-mapper. This page documents the objects that can be passed to reg-mapper in the input file, and what they represent.

# Input Objects
## Register Maps
Register maps contain a list of registers. The name of each object will be used as the register map name. They have the following attributes.
##### Width
The width in bits of each register contained in this register map.
##### Registers
A set of register objects.

## Registers
Registers contain bits. The name of each object will be used as the register name. They can have the following attributes.
##### Name
The name of the register.
##### Description
A description of the data in the register.
##### RW
Read and write. Defines the access writes of the register.
##### Bits
The bits attribute contains a set of bits.

## Bits
The bits attribute contains a set of bits. The name of each object will be used as the bit name. Bits can have the following attributes.
##### Description
A description of the bit.
##### Start bit
The bit index where this set of bits begins.
##### Width
The number of bits in this set.
