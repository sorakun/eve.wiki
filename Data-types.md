### Eve data types
Eve defines the following data types by default:

* `int`
* `char`
* `float`
* `bool`

`types.eve` defines other data types, such as `str` and few other pointers.
You can define your own data types using the `type` keyword. Example:
```cpp
type myint is int;
```
* Type redefinition
This is a redefinition of type int:
You can define pointers as well:
```cpp
* Pointers
type pointer_to_int is ^ int;
```
To learn more about pointers, please read this page: [https://github.com/sorakun/Eve/wiki/Eve-pointers](https://github.com/sorakun/Eve/wiki/Eve-pointers)
* Arrays
Pointers can not be used as arrays. Arrays are defined in a different manner:
```cpp
type array_of_int is array of int;
```
* Enumerators
```cpp
type Color is enum
   red, black, yellow
end
```
* Structs
Structs are classes without methods, they are defined using the `class` keyword:
```cpp
class Player
   int age;
   str name;
   int level;
end
```
* Classes
I recommend reading the next page for full details about creating classes: [https://github.com/sorakun/Eve/wiki/Object-oriented-programming](https://github.com/sorakun/Eve/wiki/Object-oriented-programming) 
   
