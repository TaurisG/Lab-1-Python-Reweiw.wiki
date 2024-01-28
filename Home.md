# Goal
The goal of this lab is to review some of the most important parts of Python. 

# Overview
In this lab, we reviewed some of the most important parts of Python before moving on to more complex ideas and topics. We reviewed creating and adjusting lists, for and while loops, conditionals, functions, and plots.

## Functions
```python



```
## Conditionals 

## Loops and Lists
When working with lists, they are supposed to be formatted:

```python

fib = [1,2,3,5,8,13,21,34,55,84]

```

## Graphs, Plots, and Diagrams

## Other Important Figures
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