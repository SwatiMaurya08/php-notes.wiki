## File Inclusion

You can include the content of a PHP file into another PHP file before the server executes it. There are two PHP functions which can be used to included one PHP file into another PHP file.

1. The include() Function
2. The require() Function

This is a strong point of PHP which helps in creating functions, headers, footers, or elements that can be reused on multiple pages. This will help developers to make it easy to change the layout of complete website with minimal effort. If there is any change required then instead of changing thousand of files just change included file.

### The include() Function

The include() function takes all the text in a specified file and copies it into the file that uses the include function. If there is any problem in loading a file then the include() function generates a warning but the script will continue execution.

### The require() Function

The require() function takes all the text in a specified file and copies it into the file that uses the include function. If there is any problem in loading a file then the require() function generates a fatal error and halt the execution of the script.

So there is no difference in require() and include() except they handle error conditions. It is recommended to use the require() function instead of include(), because scripts should not continue executing if files are missing or misnamed.

## PHP - Files & I/O

### Opening and Closing Files

The PHP fopen() function is used to open a file. It requires two arguments stating first the file name and then mode in which to operate.

Files modes can be specified as one of the six options in this table.

1. r - Opens the file for reading only.
Places the file pointer at the beginning of the file.
2. r+ - Opens the file for reading and writing.
Places the file pointer at the beginning of the file.
3. w - Opens the file for writing only.
Places the file pointer at the beginning of the file.
and truncates the file to zero length. If files does not
exist then it attempts to create a file.
4. w+ - Opens the file for reading and writing only.
Places the file pointer at the beginning of the file.
and truncates the file to zero length. If files does not
exist then it attempts to create a file.
5. a - Opens the file for writing only.
Places the file pointer at the end of the file.
If files does not exist then it attempts to create a file.
6. a+ - Opens the file for reading and writing only.
Places the file pointer at the end of the file.
If files does not exist then it attempts to create a file.


If an attempt to open a file fails then fopen returns a value of false otherwise it returns a file pointer which is used for further reading or writing to that file.

After making a changes to the opened file it is important to close it with the fclose() function. The fclose() function requires a file pointer as its argument and then returns true when the closure succeeds or false if it fails.


### Reading a file

Once a file is opened using fopen() function it can be read with a function called fread(). This function requires two arguments. These must be the file pointer and the length of the file expressed in bytes.

The files length can be found using the filesize() function which takes the file name as its argument and returns the size of the file expressed in bytes.

So here are the steps required to read a file with PHP.
* Open a file using fopen() function.
* Get the file's length using filesize() function.
* Read the file's content using fread() function.
* Close the file with fclose() function.

### Writing a file

A new file can be written or text can be appended to an existing file using the PHP fwrite() function. This function requires two arguments specifying a file pointer and the string of data that is to be written. Optionally a third integer argument can be included to specify the length of the data to write. If the third argument is included, writing would will stop after the specified length has been reached.


### PHP Filesystem Functions

The following table provides the overview of some other useful PHP filesystem functions that can be used for reading and writing the files dynamically.

**Functions**

* fgetc()	  -        Reads a single character at a time.
* fgets()   -	   Reads a single line at a time.
* fgetcsv() -	   Reads a line of comma-separated values.
* filetype()-	   Returns the type of the file.
* feof()	  -        Checks whether the end of the file has been reached.
* is_file() -        Checks whether the file is a regular file.
* is_dir()  -	   Checks whether the file is a directory.
* is_executable() -  Checks whether the file is executable.
* realpath() -	   Returns canonicalized absolute pathname.
* rmdir()	     -     Removes an empty directory.
