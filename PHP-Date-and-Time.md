## Date and Time

The PHP date() function convert a timestamp to a more readable date and time.

The computer stores dates and times in a format called UNIX Timestamp, which measures time as a number of seconds since the beginning of the Unix epoch (midnight Greenwich Mean Time on January 1, 1970 i.e. January 1, 1970 00:00:00 GMT ).

Since this is an impractical format for humans to read, PHP converts a timestamp to a format that is readable to humans and dates from your notation into a timestamp the computer understands. The syntax of the PHP date() function can be given with.

`date(format, timestamp)`

### Formatting the Dates and Times with PHP

The format parameter of the date() function is in fact a string that can contain multiple characters allowing you to generate a date string containing various components of the date and time, like day of the week, AM or PM, etc. Here are some the date-related formatting characters that are commonly used in format string:

* d - Represent day of the month; two digits with leading zeros (01 or 31)
* D - Represent day of the week in text as an abbreviation (Mon to Sun)
* m - Represent month in numbers with leading zeros (01 or 12)
* M - Represent month in text, abbreviated (Jan to Dec)
* y - Represent year in two digits (08 or 14)
* Y - Represent year in four digits (2008 or 2014)

The parts of the date can be separated by inserting other characters, like hyphens (-), dots (.), slashes (/), or spaces to add additional visual formatting.


Similarly you can use the following characters to format the time string:

* h - Represent hour in 12-hour format with leading zeros (01 to 12)
* H - Represent hour in in 24-hour format with leading zeros (00 to 23)
* i - Represent minutes with leading zeros (00 to 59)
* s - Represent seconds with leading zeros (00 to 59)
* a - Represent lowercase ante meridiem and post meridiem (am or pm)
* A - Represent uppercase Ante meridiem and Post meridiem (AM or PM)

### The PHP time() Function

The time() function is used to get the current time as a Unix timestamp (the number of seconds since the beginning of the Unix epoch: January 1 1970 00:00:00 GMT).

### The PHP mktime() Function

The mktime() function is used to create the timestamp based on a specific date and time. If no date and time is provided, the timestamp for the current date and time is returned.

The syntax of the mktime() function can be given with:

`mktime(hour, minute, second, month, day, year)`

The mktime() function can be used to find the weekday name corresponding to a particular date. To do this, simply use the 'l' (lowercase 'L') character with your timestamp.

The mktime() function can also be used to find a particular date in future after a specific time period.
