## Variables

The main way to store information in the middle of a PHP program is by using a variable.

Here are the most important things to know about variables in PHP.

All variables in PHP are denoted with a leading dollar sign ($).

* The value of a variable is the value of its most recent assignment.
* Variables are assigned with the = operator, with the variable on the left-hand side and the expression to be evaluated on the right.
* Variables can, but do not need, to be declared before assignment.
* Variables in PHP do not have intrinsic types - a variable does not know in advance whether it will be used to store a number or a string of characters.
* Variables used before they are assigned have default values.
* PHP does a good job of automatically converting types from one to another when necessary.
* PHP variables are Perl-like.


PHP has a total of eight data types which we use to construct our variables −

1. Integers − are whole numbers, without a decimal point, like 4195.

2. Doubles − are floating-point numbers, like 3.14159 or 49.1.

3. Booleans − have only two possible values either true or false.

4. NULL − is a special type that only has one value: NULL.

5. Strings − are sequences of characters, like 'PHP supports string operations.'

6. Arrays − are named and indexed collections of other values.

7. Objects − are instances of programmer-defined classes, which can package up both other kinds of values and functions that are specific to the class.

8. Resources − are special variables that hold references to resources external to PHP (such as database connections).

The first five are simple types, and the next two (arrays and objects) are compound - the compound types can package up other arbitrary values of arbitrary type, whereas the simple types cannot.


## Constant

A constant is a name or an identifier for a simple value. A constant value cannot change during the execution of the script. By default, a constant is case-sensitive. By convention, constant identifiers are always uppercase. A constant name starts with a letter or underscore, followed by any number of letters, numbers, or underscores. If you have defined a constant, it can never be changed or undefined.

To define a constant you have to use define() function and to retrieve the value of a constant, you have to simply specifying its name. Unlike with variables, you do not need to have a constant with a $. You can also use the function constant() to read a constant's value if you wish to obtain the constant's name dynamically.

**constant() function**
As indicated by the name, this function will return the value of the constant.

This is useful when you want to retrieve value of a constant, but you do not know its name, i.e. It is stored in a variable or returned by a function.

**constant() example**
```php
<?php
   define("MINSIZE", 50);
   
   echo MINSIZE;
   echo constant("MINSIZE"); // same thing as the previous line
?>
php
```

Only scalar data (boolean, integer, float and string) can be contained in constants.

**Differences between constants and variables are**

1. There is no need to write a dollar sign ($) before a constant, where as in Variable one has to write a dollar sign.

2. Constants cannot be defined by simple assignment, they may only be defined using the define() function.

3. Constants may be defined and accessed anywhere without regard to variable scoping rules.

4. Once the Constants have been set, may not be redefined or undefined.


### Global Variables - Superglobals

Some predefined variables in PHP are "superglobals", which means that they are always accessible, regardless of scope - and you can access them from any function, class or file without having to do anything special.

The PHP superglobal variables are:

1. $GLOBALS
2. $_SERVER
3. $_REQUEST
4. $_POST
5. $_GET
6. $_FILES
7. $_ENV
8. $_COOKIE
9. $_SESSION