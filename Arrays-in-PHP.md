## Arrays

Arrays in PHP is a type of data structure that allows us to store multiple elements of similar data type under a single variable thereby saving us the effort of creating a different variable for every data. The arrays are helpful to create a list of elements of similar types, which can be accessed using their index or key. Suppose we want to store five names and print them accordingly. This can be easily done by the use of five different string variables. But if instead of five, the number rises to hundred, then it would be really difficult for the user or developer to create so much different variables. Here array comes into play and helps us to store every element within a single variable and also allows easy access using an index or a key. An array is created using an array() function in PHP.

There are three different kind of arrays and each array value is accessed using an ID c which is called array index.

1. **Numeric array** − An array with a numeric index. Values are stored and accessed in linear fashion.

2. **Associative array** − An array with strings as index. This stores element values in association with key values rather than in a strict linear index order.

3. **Multidimensional array** − An array containing one or more arrays and values are accessed using multiple indices

**NOTE **− Built-in array functions is given in function reference PHP Array Functions

### Indexed Arrays

An indexed or numeric array stores each array element with a numeric index. 

**Note:** In an indexed or numeric array, the indexes are automatically assigned and start with 0, and the values can be any data type.

### Associative Arrays

The associative arrays are very similar to numeric arrays in term of functionality but they are different in terms of their index. Associative array will have their index as string so that you can establish a strong association between key and values.

To store the salaries of employees in an array, a numerically indexed array would not be the best choice. Instead, we could use the employees names as the keys in our associative array, and the value would be their respective salary.

**NOTE** − Don't keep associative array inside double quote while printing otherwise it would not return any value.

### Multidimensional Arrays

A multi-dimensional array each element in the main array can also be an array. And each element in the sub-array can be an array, and so on. Values in the multi-dimensional array are accessed using multiple index.


