```python
+  plus or add
-  minus or substract
/  slash is divide
%  percent 
<  less-than
>  greater-than
<=  less-than-equal
>=  greater-than-equal

```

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
This takes the division module and imports it so you can use it so make sure you add this at the top of your script.

Building from the previous example:

```python
height = 74
weight = 220
# BMI figure = ( Weight in Pounds / ( Height in inches x Height in inches ) ) x 703
bmi = round((weight / height**2) * 703)
```
Now, combine the previous example inputs and create a program that takes a value from the user and calculates BMI.

Output:
<a href="https://ibb.co/d1SdE6"><img src="https://preview.ibb.co/iveEnR/Screen_Shot_2018_01_09_at_3_39_16_PM.png" alt="Screen_Shot_2018_01_09_at_3_39_16_PM" border="0"></a>



Solution:
<a href="https://ibb.co/cvndE6"><img src="https://preview.ibb.co/jNJUMm/Screen_Shot_2018_01_09_at_3_40_05_PM.png" alt="Screen_Shot_2018_01_09_at_3_40_05_PM" border="0"></a>

