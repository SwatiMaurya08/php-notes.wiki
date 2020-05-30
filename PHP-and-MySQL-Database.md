## PHP and MySQL Database

### PHP MySQL Introduction

**What is MySQL**

MySQL is one of the most popular relational database system being used on the Web today. It is freely available and easy to install.

MySQL database stores data into tables like other relational database. A table is a collection of related data, and it is divided into rows and columns.

**Talking to MySQL Databases with SQL**

SQL, the Structured Query Language, is a simple, standardized language for communicating with relational databases like MySQL. With SQL you can perform any database-related task, such as creating databases and tables, saving data in database tables, query a database for specific records, deleting and updating data in databases.

### PHP Connect to MySQL Server

**Ways of Connecting to MySQL through PHP**

In order to store or access the data inside a MySQL database, you first need to connect to the MySQL database server. PHP offers two different ways to connect to MySQL server: `MySQLi` (Improved MySQL) and `PDO` (PHP Data Objects) extensions.

While the `PDO` extension is more portable and supports more than twelve different databases, `MySQLi` extension as the name suggests supports MySQL database only. `MySQLi` extension however provides an easier way to connect to, and execute queries on, a MySQL database server. Both `PDO` and `MySQLi` offer an object-oriented API, but `MySQLi` also offers a procedural API which is relatively easy for beginners to understand.


**Connecting to MySQL Database Server**

In PHP you can easily do this using the `mysqli_connect()` function. All communication between PHP and the MySQL database server takes place through this connection. Here're the basic syntaxes for connecting to MySQL using MySQLi and PDO extensions:


1. Syntax: MySQLi, Procedural way
```php
$link = mysqli_connect("hostname", "username", "password", "database");
```

2. Syntax: MySQLi, Object Oriented way
```php
$mysqli = new mysqli("hostname", "username", "password", "database");
```

3. Syntax: PHP Data Objects (PDO) way
```php
$pdo = new PDO("mysql:host=hostname;dbname=database", "username", "password");
```

The hostname parameter in the above syntax specify the host name (e.g. localhost), or IP address of the MySQL server, whereas the username and password parameters specifies the credentials to access MySQL server, and the database parameter, if provided will specify the default MySQL database to be used when performing queries.


### PHP MySQL Create Database

**Creating MySQL Database Using PHP**

Before saving or accessing the data, we need to create a database first. The CREATE DATABASE statement is used to create a new database in MySQL.

Let's make a SQL query using the CREATE DATABASE statement, after that we will execute this SQL query through passing it to the PHP `mysqli_query()` function to finally create our database. 


### PHP MySQL Create Tables

**Creating Tables inside MySQL Database Using PHP**

A table organizes the information into rows and columns.

The SQL CREATE TABLE statement is used to create a table in database.

Let's make a SQL query using the CREATE TABLE statement, after that we will execute this SQL query through passing it to the PHP mysqli_query() function to finally create our table.

### PHP MySQL INSERT Query

**Inserting Data into a MySQL Database Table**

The INSERT INTO statement is used to insert new rows in a database table.

Let's make a SQL query using the INSERT INTO statement with appropriate values, after that we will execute this insert query through passing it to the PHP mysqli_query() function to insert data in table.

**Inserting Multiple Rows into a Table**

You can also insert multiple rows into a table with a single insert query at once. To do this, include multiple lists of column values within the INSERT INTO statement, where column values for each row must be enclosed within parentheses and separated by a comma.


### PHP MySQL Prepared Statements

**What is Prepared Statement**

A prepared statement (also known as parameterized statement) is simply a SQL query template containing placeholder instead of the actual parameter values. These placeholders will be replaced by the actual values at the time of execution of the statement.

MySQLi supports the use of anonymous positional placeholder (?), as shown below:
```php
INSERT INTO persons (first_name, last_name, email) VALUES (?, ?, ?);
```

While, PDO supports both anonymous positional placeholder (?), as well as the named placeholders. A named placeholder begins with a colon (:) followed by an identifier, like this:
```php
INSERT INTO persons (first_name, last_name, email)
VALUES (:first_name, :last_name, :email);
```

The prepared statement execution consists of two stages: prepare and execute.

* **Prepare** — At the prepare stage a SQL statement template is created and sent to the database server. The server parses the statement template, performs a syntax check and query optimization, and stores it for later use.

* **Execute** — During execute the parameter values are sent to the server. The server creates a statement from the statement template and these values to execute it.

Prepared statements is very useful, particularly in situations when you execute a particular statement multiple times with different values, for example, a series of INSERT statements.


**Advantages of Using Prepared Statements**

* A prepared statement can execute the same statement repeatedly with high efficiency, because the statement is parsed only once again, while it can be executed multiple times.
* It also minimize bandwidth usage, since upon every execution only the placeholder values need to be transmitted to the database server instead of the complete SQL statement.
* Prepared statements also provide strong protection against SQL injection, because parameter values are not embedded directly inside the SQL query string.
* The parameter values are sent to the database server separately from the query using a different protocol and thus cannot interfere with it. The server uses these values directly at the point of execution, after the statement template is parsed.


```php
// Prepare an insert statement
$sql = "INSERT INTO persons (first_name, last_name, email) VALUES (?, ?, ?)";
 
if($stmt = mysqli_prepare($link, $sql)){
    // Bind variables to the prepared statement as parameters
    mysqli_stmt_bind_param($stmt, "sss", $first_name, $last_name, $email);
    
    /* Set the parameters values and execute
    the statement again to insert another row */
    $first_name = "Hermione";
    $last_name = "Granger";
    $email = "hermionegranger@mail.com";
    mysqli_stmt_execute($stmt);
    
    /* Set the parameters values and execute
    the statement to insert a row */
    $first_name = "Ron";
    $last_name = "Weasley";
    $email = "ronweasley@mail.com";
    mysqli_stmt_execute($stmt);
    
    echo "Records inserted successfully.";
} else{
    echo "ERROR: Could not prepare query: $sql. " . mysqli_error($link);
}
```

**Explanation of Code (Procedural style)**


Inside the SQL INSERT statement of the example above, the question marks is used as the placeholders for the first_name, last_name, email fields values.

The `mysqli_stmt_bind_param()` bind variables to the placeholders (`?`) in the SQL statement template. The placeholders (`?`) will be replaced by the actual values held in the variables at the time of execution. The type definition string provided as second argument i.e. the `"sss"` string specifies that the data type of each bind variable is string.

The type definition string specify the data types of the corresponding bind variables and contains one or more of the following four characters:

* b — binary (such as image, PDF file, etc.)
* d — double (floating point number)
* i — integer (whole number)
* s — string (text)

The number of bind variables and the number of characters in type definition string must match the number of placeholders in the SQL statement template.


### PHP MySQL Last Inserted ID

**How to Get the ID of Last Inserted Row**

In the PHP MySQL insert chapter you've learnt MySQL automatically generate an unique ID for the `AUTO_INCREMENT` column each time you insert a new record or row into the table. However, there are certain situations when you need that automatically generated ID to insert it into a second table. In these situations you can use the PHP `mysqli_insert_id()` function to retrieve the most recently generated ID.

```php
// Attempt insert query execution
$sql = "INSERT INTO persons (first_name, last_name, email) VALUES ('Ron', 'Weasley', 'ronweasley@mail.com')";
if(mysqli_query($link, $sql)){
    // Obtain last inserted id
    $last_id = mysqli_insert_id($link);
    echo "Records inserted successfully. Last inserted ID is: " . $last_id;
} else{
    echo "ERROR: Could not able to execute $sql. " . mysqli_error($link);
}
```

### PHP MySQL SELECT Query

**Selecting Data From Database Tables**

So far you have learnt how to create database and table as well as inserting data. Now it's time to retrieve data what have inserted in the preceding tutorial. The SQL SELECT statement is used to select the records from database tables. Its basic syntax is as follows:

```php
SELECT column1_name, column2_name, columnN_name FROM table_name;
``

```php
// Attempt select query execution
$sql = "SELECT * FROM persons";
if($result = mysqli_query($link, $sql)){
    if(mysqli_num_rows($result) > 0){
        echo "<table>";
            echo "<tr>";
                echo "<th>id</th>";
                echo "<th>first_name</th>";
                echo "<th>last_name</th>";
                echo "<th>email</th>";
            echo "</tr>";
        while($row = mysqli_fetch_array($result)){
            echo "<tr>";
                echo "<td>" . $row['id'] . "</td>";
                echo "<td>" . $row['first_name'] . "</td>";
                echo "<td>" . $row['last_name'] . "</td>";
                echo "<td>" . $row['email'] . "</td>";
            echo "</tr>";
        }
        echo "</table>";
        // Free result set
        mysqli_free_result($result);
    } else{
        echo "No records matching your query were found.";
    }
```

**Explanation of Code (Procedural style)**

In the example above, the data returned by the `mysqli_query()` function is stored in the $result variable. Each time `mysqli_fetch_array()` is invoked, it returns the next row from the result set as an array. The while loop is used to loops through all the rows in the result set. Finally the value of individual field can be accessed from the row either by passing the field index or field name to the $row variable like $row['id'] or $row[0], $row['first_name'] or $row[1], $row['last_name'] or $row[2], and $row['email'] or $row[3].

If you want to use the for loop you can obtain the loop counter value or the number of rows returned by the query by passing the $result variable to the `mysqli_num_rows()` function. This loop counter value determines how many times the loop should run.

* `mysqli_fetch_array()` - The fetch_array() / mysqli_fetch_array() function fetches a result row as an associative array, a numeric array, or both.

* `mysqli_num_rows()` - The mysqli_num_rows() function returns the number of rows in a result set.

* `mysqli_free_result()` - The mysqli_free_result() function frees the memory associated with the result.


### PHP MySQL WHERE Clause

**Filtering the Records**

The WHERE clause is used to extract only those records that fulfill a specified condition.

The basic syntax of the WHERE clause can be given with:
```php
SELECT column_name(s) FROM table_name WHERE column_name operator value
```

### PHP MySQL LIMIT Clause

**Limiting Result Sets**

The LIMIT clause is used to constrain the number of rows returned by the SELECT statement. This feature is very helpful for optimizing the page loading time as well as to enhance the readability of a website. For example you can divide the large number of records in multiple pages using pagination, where limited number of records will be loaded on every page from the database when a user request for that page by clicking on pagination link.

The basic syntax of the LIMIT clause can be given with:
```php
SELECT column_name(s) FROM table_name LIMIT row_offset, row_count;
```

The LIMIT clause accepts one or two parameters which must be a nonnegative integer:

* When two parameters are specified, the first parameter specifies the offset of the first row to return i.e. the starting point, whereas the second parameter specifies the number of rows to return. The offset of the first row is 0 (not 1).
* Whereas, when only one parameter is given, it specifies the maximum number of rows to return from the beginning of the result set.

### PHP MySQL ORDER BY Clause

**Ordering the Result Set**

The ORDER BY clause can be used in conjugation with the SELECT statement to see the data from a table ordered by a specific field. The ORDER BY clause lets you define the field name to sort against and the sort direction either ascending or descending.

The basic syntax of this clause can be given with:
```php
SELECT column_name(s) FROM table_name ORDER BY column_name(s) ASC|DESC
```

NOTE: By default the ORDER BY clause sort the results in ascending order. If you want to sort the records in a descending order, you can use the DESC keyword.


### PHP MySQL UPDATE Query

**Updating Database Table Data**

The UPDATE statement is used to change or modify the existing records in a database table. This statement is typically used in conjugation with the WHERE clause to apply the changes to only those records that matches specific criteria.

The basic syntax of the UPDATE statement can be given with:
```php
UPDATE table_name SET column1=value, column2=value2,... WHERE column_name=some_value
```

### PHP MySQL DELETE Query

**Deleting Database Table Data**

Just as you insert records into tables, you can delete records from a table using the SQL DELETE statement. It is typically used in conjugation with the WHERE clause to delete only those records that matches specific criteria or condition.

The basic syntax of the DELETE statement can be given with:
```php
DELETE FROM table_name WHERE column_name=some_value
```

