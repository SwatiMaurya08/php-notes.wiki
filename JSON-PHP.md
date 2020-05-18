## JSON PHP 

**What is JSON ?**

JSON stands for JavaScript Object Notation. JSON is a standard lightweight data-interchange format which is quick and easy to parse and generate.

JSON, like XML, is a text-based format that's easy to write and easy to understand for both humans and computers, but unlike XML, JSON data structures occupy less bandwidth than their XML versions. JSON is based on two basic structures:

1. **Object:** This is defined as a collection of key/value pairs (i.e. key:value). Each object begins with a left curly bracket { and ends with a right curly bracket }. Multiple key/value pairs are separated by a comma ,.
2. **Array:** This is defined as an ordered list of values. An array begins with a left bracket [ and ends with a right bracket ]. Values are separated by a comma ,.

In JSON, keys are always strings, while the value can be a string, number, true or false, null or even an object or an array. Strings must be enclosed in double quotes " and can contain escape characters such as \n, \t and \. 

### Parsing JSON with PHP

JSON data structures are very similar to PHP arrays. PHP has built-in functions to encode and decode JSON data. These functions are `json_encode()` and `json_decode()`, respectively. Both functions only works with UTF-8 encoded string data.

### Encoding JSON Data in PHP

In PHP the `json_encode()` function is used to encode a value to JSON format. The value being encoded can be any PHP data type except a resource, like a database or file handle. The below example demonstrates how to encode a PHP associative array into a JSON object:

The `json_encode()` function is an inbuilt function in PHP which is used to convert PHP array or object into JSON representation.

**Syntax :** `string json_encode( $value, $option, $depth )`

**Parameters:**

* **$value:** It is a mandatory parameter which defines the value to be encoded.
* **$option:** It is optional parameter which defines the Bitmask consisting of JSON_FORCE_OBJECT, JSON_HEX_QUOT, JSON_HEX_TAG, JSON_HEX_AMP, JSON_HEX_APOS, JSON_INVALID_UTF8_IGNORE, JSON_INVALID_UTF8_SUBSTITUTE, JSON_NUMERIC_CHECK, JSON_PARTIAL_OUTPUT_ON_ERROR, JSON_PRESERVE_ZERO_FRACTION, JSON_PRETTY_PRINT, JSON_UNESCAPED_LINE_TERMINATORS, JSON_UNESCAPED_SLASHES, JSON_UNESCAPED_UNICODE, JSON_THROW_ON_ERROR.
* **$depth:** It is optional parameter which sets the maximum depth. Its value must be greater than zero.
* **Return Value:** This function returns a JSON representation on success or false on failure.


Example1:
```php
<?php
$age = array("Peter"=>35, "Ben"=>37, "Joe"=>43);

echo json_encode($age);
?>
```
**OUPUT:** `{"Peter":35,"Ben":37,"Joe":43}`

Example2:
```php
<?php
$cars = array("Volvo", "BMW", "Toyota");

echo json_encode($cars);
?>
```
**OUTPUT:** `["Volvo","BMW","Toyota"]`

You can also force `json_encode()` function to return an PHP indexed array as JSON object by using the `JSON_FORCE_OBJECT` option, as shown in the example below:

Example: 
```php 
<?php
// An indexed array
$colors = array("Red", "Green", "Blue", "Orange");
 
echo json_encode($colors, JSON_FORCE_OBJECT);
?>
```
**OUTPUT:** `{"0":"Red","1":"Green","2":"Blue","3":"Orange"}`

### Decoding JSON Data in PHP

Decoding JSON data is as simple as encoding it. You can use the PHP `json_decode()` function to convert the JSON encoded string into appropriate PHP data type. 

Example:
```php
<?php
// Store JSON data in a PHP variable
$json = '{"Peter":65,"Harry":80,"John":78,"Clark":90}';
 
var_dump(json_decode($json));
?>
```
**OUTPUT:** `object(stdClass)#1 (4) { ["Peter"]=> int(65) ["Harry"]=> int(80) ["John"]=> int(78) ["Clark"]=> int(90) }`

By default the `json_decode()` function returns an object. However, you can optionally specify a second parameter $assoc which accepts a boolean value that when set as true JSON objects are decoded into associative arrays. It is false by default.

Example:
```php
<?php
// Store JSON data in a PHP variable
$json = '{"Peter":65,"Harry":80,"John":78,"Clark":90}';
 
var_dump(json_decode($json, true));
?>
```
**OUTPUT:** `array(4) { ["Peter"]=> int(65) ["Harry"]=> int(80) ["John"]=> int(78) ["Clark"]=> int(90) }`

### PHP - Accessing the Decoded Values

Here are two examples of how to access the decoded values from an object and from an associative array:
Example:
```php
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Access a Value of JSON Object in PHP</title>
</head>
<body>

<?php
// Assign JSON encoded string to a PHP variable
$json = '{"Peter":65,"Harry":80,"John":78,"Clark":90}';
 
// Decode JSON data to PHP associative array
$arr = json_decode($json, true);

// Access values from the associative array
echo $arr["Peter"] . "<br>";  // Output: 65
echo $arr["Harry"] . "<br>";  // Output: 80
echo $arr["John"]  . "<br>";  // Output: 78
echo $arr["Clark"] . "<br>";  // Output: 90

echo "<hr>";

// Decode JSON data to PHP object
$obj = json_decode($json);

// Access values from the returned object
echo $obj->Peter . "<br>";   // Output: 65
echo $obj->Harry . "<br>";   // Output: 80
echo $obj->John  . "<br>";   // Output: 78
echo $obj->Clark . "<br>";   // Output: 90
?>

</body>
</html>  
```

### PHP - Looping Through the Values

You can also loop through the values with a `foreach()` loop:

Example: 

This example shows how to loop through the values of a PHP object:
```php
<?php
$jsonobj = '{"Peter":35,"Ben":37,"Joe":43}';

$obj = json_decode($jsonobj);

foreach($obj as $key => $value) {
  echo $key . " => " . $value . "<br>";
}
?>
```

Example:

This example shows how to loop through the values of a PHP associative array:
```php
<?php
$jsonobj = '{"Peter":35,"Ben":37,"Joe":43}';

$arr = json_decode($jsonobj, true);

foreach($arr as $key => $value) {
  echo $key . " => " . $value . "<br>";
}
?>
```