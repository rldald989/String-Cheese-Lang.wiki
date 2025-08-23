# String Cheese Lang
To "print" or "read" in the String Cheese Lang, you will need to first define a variable, as described in _**"Variables"**_. There are two types of "print" and two types of "read". First `print :` which prints a without adding a new line, and `printl :` which adds a new line. Next is read, with `read :` which won't read the whole line, and `readl :` which does read the whole line.

# Examples
```
int a : 5
print : a
print : "5"
```
This will print the int a without adding a newline, which will be 5.
On the line after "print : a" it is demonstrated that you can print a string directly instead of having to define it first.
```
string day : "The day is "
printl : day
printl : "The day is "
```
This will print the string variable "day" and add a new line.
As you can see you are also able to print strings directly, just like with the regular "print" statement.
```
string input : ""

read : input
readl : input
```
This will read input from whatever terminal you use and store it into the string "input", keep in mind only the first word will be read in.
However, the next line, "readl" will read in the full line and store it in the "input" string variable.