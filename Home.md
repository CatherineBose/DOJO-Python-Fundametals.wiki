Welcome to the DOJO-Python-Fundametals wiki!
Coding Dojo: Python day 2: Functions and String
Dictionary/hashTable/ Associative array all are key value pair

Dictionary is mutable, list is mutable
Tuples are immutable cannot be changed but it is a pointer so it can be pointed to another location in memory

Brackets 
{} dictionary
[] list
() tuples

Dictionary is not ordered/ unordered but is not random:
Dictionary is hashed in background

Keyword for function
In javascript it is fun
In python it is def funName(name):
  Greeting  = “HI {}”.format(name)
Return greeting
Print sayname(‘’Anna”)
NOTE: function is what it returns

Chaining functions

sayname(“Kermit”).split(“e”
)


Multiple comments: use ‘’’ for a comment block
'''
Triple quotations allow us to comment across multiple lines as long as
'''
In Python, (almost) everything is an object.

Strings in python:
Print function
1.print "this is a sample string"
2.name = "Zen"
print "My name is", name
3.first_name = "Zen"
last_name = "Coder"
print "My name is {} {}".format(first_name, last_name)
4.As you read other people's code, you may see a different method of string interpolation. It is a lesser-used and soon-to-be deprecated method that you should know about, but will not need to use.
hw = "hello %s" % 'world'
print hw
# the output would be:
# hello world
5.Built-In String Methods
String methods are functions that we can run on a string. We already showed you one above, the .format() method. Here's how to use these methods:
x = "Hello World"
print x.upper()
# output:
"HELLO WORLD"

The following is a list of commonly used string methods:
* string.count(substring): returns number of occurrences of substring in string.
* string.endswith(substring): returns a boolean based upon whether the last characters of string match substring.
* string.find(substring): returns the index of the start of the first occurrence of substring within string.
* string.isalnum(): returns boolean depending on whether the string's length is > 0 and all characters are alphanumeric (letters and numbers only). Strings that include spaces and punctuation will return False for this method. Similar methods include .isalpha(), .isdigit(), .islower(), .isupper(), and so on. All return booleans.
* string.join(list): returns a string that is all strings within our set (in this case a list) concatenated.
* string.split(): returns a list of values where string is split at the given character. Without a parameter the default split is at every space.

Lists
A list, also known as an array in other programming languages, is a data type that allows you to hold groups of values. Think of a list like a dresser with multiple drawers in which each drawer stores some information. Lists are created with values inside of square brackets [], where each value is separated by a comma. After a list is created, it can still be updated by adding values and/or by deleting values. An empty list is simply [ ].
ninjas = ['Rozen', 'KB', 'Oliver']
my_list = ['4', ['list', 'in', 'a', 'list'], 987]
empty_list = []

Important Note:
In Python, the elements of a list do not have to be of the same data type. A list can be a mixture of any Python data types, including, tuples, strings, numeric, and even a list itself (a list within a list). An example:

Crazy things that python can do:
You can multiply an array with an integer and it would mum the elements in array
Fruits =[‘apple’, ‘banana’, ‘orange’]
Veg = [‘lettuce’, ‘cucumber’, ‘carrots’]
fruits_and_vegetables = fruit + vegetables
Print fruits_and_vegetables
Salad = 3*Veg
Print salad : [‘lettuce’, ‘cucumber’, ‘carrots’ , ‘lettuce’, ‘cucumber’, ‘carrots’, ‘lettuce’, ‘cucumber’, ‘carrots’]

Manipulating Lists
Here's a useful example of a method that we will use to manipulate lists:
<list>.append(<new_element>)
Appends a new item onto the end of the given list. You can pass any data type into this function.
x = [1,2,3,4,5]
x.append(99)
print x
#the output would be [1,2,3,4,5,99]

It's important to know that Python uses [ ] characters to return a copy of the list, constrained to the specified indices. This can be thought of as behaving like the slice function in JavaScript. The starting index and ending index should be separated by the ":"character.
x = [99,4,2,5,-3];
print x[:]
#the output would be [99,4,2,5,-3]
print x[1:]
#the output would be [4,2,5,-3];
print x[:4]
#the output would be [99,4,2,5]
print x[2:4]
#the output would be [2,5];
Copy

List Built-in Functions
len(sequence): Returns the number of items in a sequence.
my_list = [1, 'Zen', 'hi']
print len(my_list)

Some built-in functions for sequences:
* enumerate(sequence) used in a for loop context to return two-item-tuple for each item in the list indicating the index followed by the value at that index.
* >>> choices = ['pizza', 'pasta', 'salad', 'nachos']
>>> list(enumerate(choices))
=> [(0, 'pizza'), (1, 'pasta'), (2, 'salad'), (3, 'nachos')]
We may easily change the start count/index with help of enumerate(sequence, start=0)
for index, item in enumerate(choices, start = 1):
    print index, item
or simply with a number as the second parameter
for index, item in enumerate(choices, 1):
    print index, item

* 
* map(function, sequence) applies the function to every item in the sequence you pass in. Returns a list of the results.
* min(sequence) returns the lowest value in a sequence.
* sorted(sequence) returns a sorted sequence

The following are some commonly used list methods:
* list.extend(list2) adds all values from a second sequence to the end of the original sequence.
* list.pop(index) remove a value at given position. if no parameter is passed, defaults to final value in the list.
* list.index(value) returns the index position in a list for the given parameter.

Conditional Expressions
# if statement:
if <condition>:
  # do something
# if-else statement:
elif <condition>:
  # do something
else:
  # do this instead
Copy

Comparison and Logic Operators
Here is a table of the comparison operators you can use in your Python programs.
Operator	Description	Example
==	Checks if the value of two operands are equal or not, if yes then condition becomes true.	(1 == 2) is not true. 
(1 == 1) is true. 
!=	Checks if the value of two operands are equal or not, if values are not equal then condition becomes true.	(1 != 2) is true.
<>	Checks if the value of two operands are equal or not, if values are not equal then condition becomes true.	(1 <> 2) is true. This is similar to != operator.*
>	Checks if the value of left operand is greater than the value of right operand, if yes then condition becomes true.	(1 > 2) is not true.
<	Checks if the value of left operand is less than the value of right operand, if yes then condition becomes true.	(1 < 2) is true.
>=	Checks if the value of left operand is greater than or equal to the value of right operand, if yes then condition becomes true.	(1 >= 2) is not true.
<=	Checks if the value of left operand is less than or equal to the value of right operand, if yes then condition becomes true.	(1 <= 2) is true.
and 	Checks each expression on the left and right. If both are true then this evaluates true. If either or both expressions are false then this is false	(1 <= 2 and 2 <= 3) is true. 
(1 <= 2 and 2 >= 3) is false. 
(1 >= 2 and 2 >= 3) is false. 
or 	Checks each expression on the left and right. If either of the expressions are true then this evaluates true. If both expressions are false then this is false.	(1 <= 2 or 2 >= 3) is true. 
(1 <= 2 or 2 <= 3) is true. 
(1 >= 2 or 2 >= 3) is false. 
not 	Reverses the true-false value of the operand	not(true) is false. 
not(false) is true. 
not(1 >= 2) is true. 
not(1 =< 2) is false. 
not(1 <= 2 and 2 =< 3) is false. 
not(1 >= 2 or 2 >= 3) is true. 

Loops
FOR
or <counter> in <sequence or range>:
  # do something
While Loops
while <expression>:
  # do something

Loop Control
The continue statement returns the control to the beginning of the loop. The continue statement rejects -- or skips -- all the remaining statements in the current iteration of the loop, and continues normal execution at the top of the loop. The continuestatement is very useful when you want to skip one or more loop iterations, but keep looping to the end.

Pass
The pass statement is used when a statement is required syntactically but you do not want any command or code to execute.

for val in my_string:
  pass

Else
There are certain conditions that we give for every loop that we have, but what if the condition was not met and we still would like to do something if that happens? We can then use else. Yes, that is right, else in a loop.
x = 3
y = x
while y > 0:
  print y
  y = y - 1
  if y == 0:
    break
else:
 print "Final else statement"


Python's range() Parameters
The range() function has two sets of parameters, as follows:
range(stop)
* stop: Number of integers (whole numbers) to generate, starting from zero. eg. range(3) == [0, 1, 2].
range([start], stop[, step])
* start: Starting number of the sequence.
* stop: Generate numbers up to, but not including this number.
* step: Difference between each number in the sequence.
	>>> # One parameter
>>> for i in range(5):
...     print(i)
... 
0
1
2
3
4
>>> # Two parameters
>>> for i in range(3, 6):
...     print(i)
... 
3
4
5
>>> # Three parameters
>>> for i in range(4, 10, 2):
...     print(i)
... 
4
6
8
>>> # Going backwards
>>> for i in range(0, -10, -2):
...     print(i)
... 
0
-2
-4
-6
-8
