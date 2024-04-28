# Python

Python is a very powerful and widely-used language that will allow us to quickly build fairly complicated web applications.
When looking at outside resources, be careful to make sure they’re using the same version.

`print("Hello, world!")`

When you type python file.py in your terminal, a program called an interpreter, which you downloaded together with Python, reads through your file line by line, and executes each line of the code. This is different than languages like C or Java, which need to be compiled into machine code before they can be run.

## Variables
**A key part of any programming language is the ability to create and manipulate variables.**
In order to assign a value to a variable in Python, the syntax looks like this:

* a = 28
* b = 1.5
* c = "Hello!"
* d = True
* e = None

Each of these lines is taking the value to the right of the =, and storing it in the variable name to the left.
Python variable types are inferred, meaning that while each variable does have a type, we do not have to explicitly state which type it is when we create the variable. Some of the most common variable types are:

* int: An integer
* float: A decimal number
* str: A string, or sequence of characters
* bool: A value that is either True or False
* NoneType: A special value (None) indicating the absence of a value.

Now, we’ll work on writing a more interesting program that can take input from the user and say hello to that user.

`name = input("Name: ")` <p>
`print("Hello, " + name)`

A couple of things to point out here:
* In the first line, instead of assigning the variable name to an explicit value, we’re assigning it to whatever the input function returns.
* In the second line, we’re using the + operator to combine, or concatenate, two strings. In python, the + operator can be used to add numbers or concatenate strings and lists.

## Formatting Strings

* While we can use the + operator to combine strings as we did above, in the latest versions of python, there are even easier ways to work with strings, known as [formatted strings](https://realpython.com/python-f-strings/), or f-strings for short.
* To indicate that we’re using formatted strings, we simply add an f before the quotation marks. For example, instead of using "Hello, " + name as we did above, we could write f"Hello, {name}" for the same result. We can even plug a function into this string if we want, and turn our program above into twice lines:
`name = input("Name: ")`<p>
`print(f"Hello, {name}")`

## Conditions
Just like in other programming languages, Python gives us the ability to run different segments of code based on different [conditions](https://realpython.com/python-conditional-statements/). 

## Sequences 
One of the most powerful parts of the Python language is its ability to work with sequences of data in addition to individual variables.
Mutable means that once a sequence has been defined, we can change individual elements of that sequence
Ordered means that the order of the objects matters

## Strings
Ordered: Yes
Mutable: No

We’ve already looked at strings a little bit, but instead of just variables, we can think of a string as a sequence of characters. This means we can access individual elements within the string! For example:

`name = "Harry"`<p>
`print(name[0])`<p>
`print(name[1])`

## Lists
Ordered: Yes
Mutable: Yes
A [Python list](https://www.w3schools.com/python/python_lists.asp) allows you to store any variable types. We create a list using square brackets and commas, as shown below. Similarly to strings, we can print an entire list, or some individual elements. We can also add elements to a list using append, and sort a list using sort
<p>
 `# This is a Python comment` <p>
`names = ["Harry", "Ron", "Hermione"]` <p>
`Print the entire list:`
`print(names)`
Print the second element of the list:
`print(names[1]`
Add a new name to the list:
`names.append("Draco")`
Sort the list:
`names.sort()`
Print the new list:
`print(names)`

## Loops

Loops are an incredibly important part of any programming language, and in Python, they come in two main forms: [for loops](https://www.w3schools.com/python/python_for_loops.asp) and [while loops](https://www.w3schools.com/python/python_while_loops.asp).
For now, we’ll focus on For Loops.
For loops are used to iterate over a sequence of elements, performing some block of code (indented below) for each element in a sequence. For example, the following code will print out the numbers from 0 to 5:
<p>

`for i in [0, 1, 2, 3, 4, 5]:`<p>
    `print(i)`

Output:<p>
0 <p>
1 <p>
2 <p>
3 <p>
4 <p>
5 <p>


We can condense this code using the python range function, which allows us to easily get a sequence of numbers. The following code gives the exact same result as our code from above: <p>
`for i in range(6):`<p>
    `print(i)`

Output: <p>
0 <p>
1 <p>
2 <p>
3 <p>
4 <p>
5 <p>


This type of loop can work for any sequence! For example, if we wish to print each name in a list, we could write the code below:
Create a list:<p>

names = ["Harry", "Ron", "Hermione"] <p>

Print each name:<p>
`for name in names:`<p>
    `print(name)`<p>

Output:<p>
Harry <p>
Ron <p>
Hermione <p>


We can get even more specific if we want, and loop through each character in a single name 
`name = "Harry"` <p>
`for char in name:` <p>
    `print(char)`

Output:<p>
H <p>
a <p>
r <p>
r <p>
y <p>
