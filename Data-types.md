Eve, like any other language, contain predefined data types, which are the following:
* `int`
* `char`
* `float`
* `bool`
* `str`

The `str` data type, which is string, is nothing but an array of `char`. However, while assigning it a value, user can use any of the following methods:
```
str myString = "Good bye cruel world!\n";
```
or
```
str myString = ['G', 'o', 'o', 'd', ' ', 'b', 'y', 'e', ' ', 'c', 'r', 'u', 'e', 'l', ' ', 'w', 'o', 'r', 'l', 'd', '!', '\n'];
```
That's the only difference. 
Also the `bool` which boolean data type, accepts only two values, `true` or `false`. 
You can control the precision of the value, by choosing subtypes of your data types. For example, if you are going to use only unsigned integers (means >= 0) and you need more precision, you would want to use the `long int` data type. Or in case of float, you need more precision after the floating point, you might want to use `double`. So in global, the types described below, can have subtypes, which are the following:
For `int`
* `short` 2 bytes.
* `unsigned short` 2 bytes.
* `int` 2, 4 or 8 bites.
* `unsigned int` 2, 4 or 8 bytes.
* `long` 4 or 8 bites.
* `unsigned long` 4 or 8 bites.
* `long long` (iso C99) 8 bites.
* `unsigned long long` (iso C99) 8 bites.
For `float` 
* `float` 4 bites.
* `double` 8 bites.
* `long double` 16 bites.

In eve, these data types are absolute and can not be removed, or updated.
To use such data types, here is an example
```cpp
int:long foo;
float:longdouble bar;
int:unsignedlong foobar;
```
Eve restricts assigning arbitrary from sub-data types variables. In other words, assigning `long int` to `int` will cause a compile-time error, because there is a risk, since `int` is not big enough to contain `long int`. However, the opposite is correct, since `long int` is big enough to contain an `int`. 
Same applies to `int`, if you will assign it to an `unsigned int`, you need to use the `abs` function.