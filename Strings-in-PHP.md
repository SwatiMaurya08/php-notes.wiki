## Strings

They are sequences of characters, like "PHP supports string operations".

**NOTE **− Built-in string functions is given in function reference PHP String Functions

Following are valid examples of string

1. $string_1 = "This is a string in double quotes";
2. $string_2 = "This is a somewhat longer, singly quoted string";
3. $string_39 = "This string has thirty-nine characters";
4. $string_0 = ""; // a string with zero characters

Singly quoted strings are treated almost literally, whereas doubly quoted strings replace variables with their values as well as specially interpreting certain character sequences.


There are no artificial limits on string length - within the bounds of available memory, you ought to be able to make arbitrarily long strings.

Strings that are delimited by double quotes (as in "this") are preprocessed in both the following two ways by PHP −

Certain character sequences beginning with backslash (\) are replaced with special characters

Variable names (starting with $) are replaced with string representations of their values.

The escape-sequence replacements are −

1. \n is replaced by the newline character
2. \r is replaced by the carriage-return character
3. \t is replaced by the tab character
4. \$ is replaced by the dollar sign itself ($)
5. \" is replaced by a single double-quote (")
6. \\ is replaced by a single backslash (\)

### strlen() - Return the Length of a String

The PHP strlen() function returns the length of a string.


### str_word_count() - Count Words in a String

The PHP str_word_count() function counts the number of words in a string.


### strrev() - Reverse a String

The PHP strrev() function reverses a string.


### strpos() - Search For a Text Within a String

The PHP strpos() function searches for a specific text within a string. If a match is found, the function returns the character position of the first match. If no match is found, it will return FALSE.


### str_replace() - Replace Text Within a String

The PHP str_replace() function replaces some characters with some other characters in a string.






