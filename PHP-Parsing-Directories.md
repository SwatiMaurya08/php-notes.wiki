## Parsing Directories

PHP also allows you to work with directories on the file system, for example, you can open a directory and read its contents, create or delete a directory, list all files in the directory, and so on.

### Creating a New Directory

You can create a new and empty directory by calling the PHP mkdir() function with the path and name of the directory to be created.

To make the mkdir() function work, the parent directories in the directory path parameter has to exist already, for example, if you specify the directory path as testdir/subdir than the testdir has to exist otherwise PHP will generate an error.

### Copying Files from One Location to Another

You can copy a file from one location to another by calling PHP copy() function with the file's source and destination paths as arguments. If the destination file already exists it'll be overwritten. 

### Listing All Files in a Directory

You can use the PHP scandir() function to list files and directories inside the specified path.

### Listing All Files of a Certain Type

While working on directory and file structure, sometimes you might need to find out certain types of files within the directory, for example, listing only .text or .png files, etc. You can do this easily with the PHP glob() function, which matches files based on the pattern.

The glob() function can also be used to find all the files within a directory or its subdirectories.