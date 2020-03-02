### `array_valid_index`

Returns true if the index is a valid index for the array. Otherwise returns false. 

**Example**

```
array = [0, 1, 2];
array_valid_index(0); //returns true
array_valid_index(3); //returns false
```
<br>
<br> 

### `array_swap_positions`

Swaps two positions in an array. It swaps the positions in place, but also returns the array. This function can be used interdependently, but it also used internally with some of the other scripts.

**Example**

```
array = [0, 1, 2];
array_swap_positions(array, 0, 2); //array equals [1, 0, 2]
```
<br>
<br> 

### `array_copy_shallow`

Performs a shallow copy of the array and returns the copied array. You must assign the returned array to a variable for it to work. This is a shallow copy, and does not copy nested levels. If you want to copy nested levels, you array_copy_deep.

**Example**

```
array_a = [0, 1];
array_copy = array_copy_shallow(array_a); //array_copy is a new array that holds the values [0, 1]
array_b = [0, 1, array_a];
array_copy_b = array_copy_shallow(array_b); //array_copy_b is a new array that holds the values [0, 1, array_a] where array_a is a reference to array_a, and not a copy of array_a
```
<br>
<br> 

### `array_copy_deep`

Performs a deep copy of the array and returns the copied array. It will copy over any nested arrays. And nested arrays will also be copies. You must assign the returned array to a variable for it to work. This is a shallow copy, and does not copy nested levels. 

**Example**

```
array_a = [0, 1];
array_b = [0, 1, array_a];
array_copy_b = array_copy_deep(array_b); //[0, 1, [0, 1]] where the nested array is a new array, not a reference to array_a
```
<br>
<br> 

### `array_add_to_end`

Adds variables to the end of an array. It does return the array; however, it will add them to the array itself. It can add as many values as you give it.

**Example**

```
array_a = [0, 1];
array_add_to_end(array_a, 2, 3, 4, 5); //array_a equals [0, 1, 2, 3, 4, 5];
```
<br>
<br> 

### `array_insert`

Inserts the values specified starting at the specified point. It does return the array; however, it will add them to the array itself. 

**Example**

```
array = [0, 1, "Hello World"];
array_insert(array, 0, 2); //array_a equals [2, 0, 1, "Hello World"];
```
<br>
<br> 

### `array_delete`

Deletes the amount of values specified starting at the specified position. **Note - returns a new array. MUST be assigned to be any use. **

**Example**

```
array = [0, 1, "Hello World"];
array = array_delete(array, 0, 2); //array_a equals ["Hello World"];
```
<br>
<br> 

### `array_splice`

First deletes the amount of values specified starting at the specified position. Then adds in the new values starting at that position.** Note - this will return a new list.**

**Example**

```
array = [0, 1, "Hello World"];
array = array_splice(array, 2, 1, 2, 3, 4, 5); //array_a equals [0, 1, 2, 3, 4, 5];
```
<br>
<br> 

### `array_splice`

First deletes the amount of values specified starting at the specified position. Then adds in the new values starting at that position.** Note - this will return a new list.**

**Example**

```
array = [0, 1, "Hello World"];
array = array_splice(array, 2, 1, 2, 3, 4, 5); //array_a equals [0, 1, 2, 3, 4, 5];
```

<br>
<br> 

### `array_join`

Combines multiple arrays into one, and returns the new array. **Note - returns a new array. MUST be assigned to be any use.**

**Example**

```
array_a = [0, 1, 2, 3, 4, 5];
array_b = [6, 7, 8];
array_join(array_a, array_b); //array_a equals [0, 1, 2, 3, 4, 5, 6, 7, 8];
```

<br>
<br> 

### `array_combine_strings`

Takes an array of strings and returns one string separated by the option string of choice. **Note: must be passed an array of strings or there will be an error.**

**Example**

```
array = ["Hello World", "Goodbye"];
string = array_combine_strings(array);  //string equals "Hello WorldGoodbye"
string = array_combine_strings(array, ", "); //string equals "Hello World, Goodbye"
```