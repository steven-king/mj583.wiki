Dialogue input from the interpreter

```python
age = input("How old are you? ")
height = input("How tall are you in inches? ")
weight = input("How much do you weigh? ")
`

Now you can display the variables with the print function.

```python
print("So, you're %r old, %r tall and %r heavy." % (age, height, weight))
```

Note, it comes in as a string so if you need numbers you need to make it an integer like this:

```python
height = int(height)
weight = int(weight)

```
More on numbers and math in the next module. 
