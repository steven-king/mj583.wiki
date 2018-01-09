Things to note: 
Must be an integer to perform math. 
You can change a string to math with 
```python 
x = int(x)
```

There is a better way to do division coming so we are going to learn to import from the future!

```python 
from __future__ import division
```
This takes the division module and imports it so you can use it.

Building from the previous example:

```python
height = 74
weight = 220
# BMI figure = ( Weight in Pounds / ( Height in inches x Height in inches ) ) x 703
bmi = round((weight / height**2) * 703)
```

