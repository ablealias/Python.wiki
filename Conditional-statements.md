### Conditional statements

Conditional statements allow us to branch execution based on the value of the expression. For example,
````
>>>expr = True
>>>if expr:
>>>print("expr is true")
````
For multiple conditions, you might be tempted to write nesting if statements. Python provides the **_elif_** keyword for eliminating the need for nested _if...else_ structure in many cases. 

````
if h > 50:
   print("Greater than 50")
elif h < 20:
   print("Less than 20")
else:
   print("Between 20 and 50")
````