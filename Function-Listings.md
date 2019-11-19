### `array_valid_index`

Returns true if the index is a valid index for the array. Otherwise returns false. 

**Example**

```
array = [0, 1, 2];
array_valid_index(0); //returns true
array_valid_index(3); //returns false
```

### `array_swap_positions`

Swaps two positions in an array. It swaps the positions in place, but also returns the array. This function can be used interdependently, but it also used internally with some of the other scripts.

**Example**

```
array = [0, 1, 2];
array_swap_positions(array, 0, 2); //array equals [1, 0, 2]
```