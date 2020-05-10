## WEB Concepts

### Identifying Browser & Platform

PHP creates some useful environment variables that can be seen in the phpinfo.php page that was used to setup the PHP environment.

One of the environment variables set by PHP is HTTP_USER_AGENT which identifies the user's browser and operating system.

PHP provides a function getenv() to access the value of all the environment variables. The information contained in the HTTP_USER_AGENT environment variable can be used to create dynamic content appropriate to the browser.


### Display Images Randomly

The PHP rand() function is used to generate a random number.i This function can generate numbers with-in a given range. The random number generator should be seeded to prevent a regular pattern of numbers being generated. This is achieved using the srand() function that specifies the seed number as its argument.

### Using HTML Forms

The most important thing to notice when dealing with HTML forms and PHP is that any form element in an HTML page will automatically be available to your PHP scripts.

* The PHP default variable $_PHP_SELF is used for the PHP script name and when you click "submit" button then same PHP script will be called and will produce following result −

* The method = "POST" is used to post user data to the server script. There are two methods of posting data to the server script which are PHP GET & POST chapter.

### Browser Redirection
The PHP header() function supplies raw HTTP headers to the browser and can be used to redirect it to another location. The redirection script should be at the very top of the page to prevent any other part of the page from loading.

The target is specified by the Location: header as the argument to the header() function. After calling this function the exit() function can be used to halt parsing of rest of the code.

### GET and POST

There are two ways the browser client can send information to the web server.

1. The GET Method
2. The POST Method

Before the browser sends the information, it encodes it using a scheme called URL encoding. In this scheme, name/value pairs are joined with equal signs and different pairs are separated by the ampersand.
```php
name1=value1&name2=value2&name3=value3
```
Spaces are removed and replaced with the + character and any other nonalphanumeric characters are replaced with a hexadecimal values. After the information is encoded it is sent to the server.


### The GET Method

The GET method sends the encoded user information appended to the page request. The page and the encoded information are separated by the ? character.
```php
http://www.test.com/index.htm?name1=value1&name2=value2
```

* The GET method produces a long string that appears in your server logs, in the browser's Location: box.
* The GET method is restricted to send upto 1024 characters only.
* Never use GET method if you have password or other sensitive information to be sent to the server.
* GET can't be used to send binary data, like images or word documents, to the server.
* The data sent by GET method can be accessed using QUERY_STRING environment variable.
* The PHP provides $_GET associative array to access all the sent information using GET method.

### The POST Method

The POST method transfers information via HTTP headers. The information is encoded as described in case of GET method and put into a header called QUERY_STRING.

* The POST method does not have any restriction on data size to be sent.
* The POST method can be used to send ASCII as well as binary data.
* The data sent by POST method goes through HTTP header so security depends on HTTP protocol. By using Secure HTTP you can make sure that your information is secure.
* The PHP provides $_POST associative array to access all the sent information using POST method.


### The $_REQUEST variable

The PHP $_REQUEST variable contains the contents of both `$_GET`, `$_POST`, and `$_COOKIE`. We will discuss `$_COOKIE` variable when we will explain about cookies.

The PHP `$_REQUEST` variable can be used to get the result from form data sent with both the GET and POST methods.

Here `$_PHP_SELF` variable contains the name of self script in which it is being called.
