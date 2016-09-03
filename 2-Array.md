# Array

## Array Length

> `array-length vA, vB`

* `A`: Destination register (4 bits)
* `B`: Array reference-bearing register (4 bits)

Store the length (number of entries) of the indicated array `vB` in the `vA`.

## Fill Array Data

> `fill-array-data vA+, :target`

* `A`: Register pair containing an array reference
* `B`: The target label defining the array-data table

Fill the given array `vA+` with the indicated data at target. The reference must be to an array of primitives, and the data table must match it in type and size. The width of the array is defined in the table.

Register pairs occupy `vX` and `vX+1`. eg `v1`, `v2`. 

Example data table:

```smali
:target
   .array-data 0x2
      0x01 0x02
      0x03 0x04
   .end array-data
```

## Filled New Array/Range

> `filled-new-array/range { vA .. vX }, Lclass;->type`

* `vA .. vX`: Range of registers containing array parameters (4 bits each)
* `B`: Type reference (16 bits)

Construct a new array of the indicated type. The type must be an array type. Reference to the newly generated array can be obtained by a `move-result-object` instruction, immediately following the `filled-new-array/range` instruction.

### Filled New Array

> `filled-new-array { vA [ vB, v.., vX ]}, Lclass;->type`

* `vA-vX`: Argument registers (4 bits each)
* `B`: Type reference

Construct a new array of the indicated type and size. The type must be an array type. Reference to the newly generated array can be obtained by a `move-result-object` instruction, immediately following the `filled-new-array` instruction.

## New Array

> `new-array vA, vB, Lclass;->type`

* `A`: Destination register (8 bits)
* `B`: Size register
* `C`: Type reference

Construct a new array of the indicated type and size. The type must be an array type.