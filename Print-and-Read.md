# Printing And Reading
In the String Cheese Lang, you are able to print and read, there are 2 ways for each in which you can do this. Looking at print, you are able to use "```print```" which prints without a newline and "```printl```" which prints with a newline (at this moment escape characters have not been implemented in strings). Now looking at read, you have "```read```" which will read in the first string in your input, and "```readl```" which will read the whole line of input. The read statements require a string to store the input.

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