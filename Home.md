# Goal
The goal of this lab is to review some of the most important parts of Python. 

# Overview
In this lab, we reviewed some of the most important parts of Python before moving on to more complex ideas and topics. We reviewed creating and adjusting lists, for and while loops, conditionals, functions, and plots.



## Lists
When working with lists, they are supposed to be formatted with a variable(x in this case) equating a series of numbers, or words(within quotations) in a comma-separated list.
```python
x = [1,2,3,4,5,6,7,8,9,10]
```

Using a print function, having the variable and [] you can call a specific entry in the list.
```python
print(x[1])
```

Using the append function you can add entries to a list, allowing them to be called on later.
```python
emptylist = []
print(emptylist)
justaddthenumbers = 16,25,121,169,225
emptylist.append(justaddthenumbers)
print()
print(emptylist)
```


**Loops
When it comes to creating a loop you have the option of creating a for loop or a while loop. A for loop is for calling specific entries in a list within a certain range.
```python
x = [0,1,2,3,4,5,6,7,8,9,10]
for b in range(0,10,2):
  print(b)
```
A while loop is for repeating the value of a variable as long as it follows a certain condition(being greater than, less than, or equal to some number).
```python
a = 0
while a < 10:
  a = a+2
  print(a)
```


## Conditionals 
When creating a conditional, the if function is used along with a number or variable and a condition to follow(greater than, less than, or equal to). If the condition is met(1 < 2) then the code below the original statement is run. 
In a conditional, there needs to be a secondary function, else, which is used to input another code should the original if statement's condition isn't met. Else statements are run regardless of the input.
Elif is the final part of a conditional, being similar to if statements since they're only run if a specific condition other than the original is met.
```python
if 18/2 > 36/4:
  print(f"18/2 = {18/2} is the larger quotient")
elif 36/4 > 18/2:
  print(f"36/4 = {36/4} is the larger quotient")
elif 36/4 == 18/2:
  print(f"36/4 = 18/2 = {36/4}")
```


## Functions
Functions are used for calculations. A variable is defined and takes in an argument, when defined, an equation using the argument is made and can be returned as a new argument specific to the variable. 
```python
feet2miles = []
def feet2miles(feet):
  miles = feet/5280
  print(miles)
```


## Plotting / Important Figures
When plotting a list or variable, import Matplotlib and Numpy and use them to create graphs and diagrams effectively. 
```python
from matplotlib import pyplot as plt
import numpy as np
```

Using the code below, a graph representing both Sine and Cosine is made:
```python
t = np.linspace(0,2*pi, 100)
y1 = np.sin(t)
y2 = np.cos(t)

plt.figure(figsize = (8,10))
plt.subplot(2,1,1)
plt.plot(t,y1,'ro',markersize=5,label='sin')
plt.legend()
plt.title("Sin")
plt.xlabel('Radians')
plt.ylabel('Radians')
plt.subplot(2,1,2)
plt.plot(t,y2,'ro',markersize=5,label='cos')
plt.legend()
plt.title("Cos")
plt.xlabel('Radians')
plt.ylabel('Radians')
```