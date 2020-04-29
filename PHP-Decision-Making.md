## Decision Making

The if, elseif ...else and switch statements are used to take decision based on the different condition.

1. **if statement** - executes some code if one condition is true.
2. **if...else statement** - executes some code if a condition is true and another code if that condition is false.
3. **if...elseif...else statement** - executes different codes for more than two conditions.
4. **switch statement** - selects one of many blocks of code to be executed.

### The IF Statement

The if statement executes some code if one condition is true.

**Syntax**
```php
if (condition) {
    code to be executed if condition is true;
}
```

### The If...Else Statement

If you want to execute some code if a condition is true and another code if a condition is false, use the if....else statement.

**Syntax**
```php
if (condition)
   code to be executed if condition is true;
else
   code to be executed if condition is false;
```

### The ElseIf Statement

If you want to execute some code if one of the several conditions are true use the elseif statement

**Syntax**
```php
if (condition)
   code to be executed if condition is true;
elseif (condition)
   code to be executed if condition is true;
else
   code to be executed if condition is false;
```

### The Switch Statement

If you want to select one of many blocks of code to be executed, use the Switch statement.

The switch statement is used to avoid long blocks of if..elseif..else code.

**Syntax**
```php
switch (expression){
   case label1:
      code to be executed if expression = label1;
      break;  
   
   case label2:
      code to be executed if expression = label2;
      break;
      default:
   
   code to be executed
   if expression is different 
   from both label1 and label2;
}
```

