Eve allow the use of Arrays. Arrays are actually data types, so they should be defined, before being used.
Example:
```cpp
#Create an array of int
type a_int is array of int;
func int main
  a_int arr;
  #: is the index operator
  arr:1 = 1;
  arr:100 = 10;
  #Arrays are dynamic by default
  #Values from 2 to 99 are initialized to 0 by default
  int x = 3;
  arr:(1+x) = 20;
end
```

There are two major problems so far, since eve aims to be dynamic (automatic array reallocation, depending on the given index, and in the mode (read or write) and bound checking to reduce run time errors), we need to find a way on how to do bound checking and array reallocation, at the same time. Also arrays must be allocated when they are first used.
Example:
```cpp
#Create an array of int
type a_int is array of int;
func int main
  a_int arr = Array(1, 2, 3);
  # this method shall create a temp array, containing 1, 2 and 3, and arr points to that temp array.
  # or
  a_int arr = {1, 2, 3};
  # arr it self should be allocated and then assigns these value inside the array.
end
```
in C this should be translate into something like
```cpp
assign_array(arr, index, size)
```
Wheere "arr" is the array, index is the index to manipulate and "size" is the total size of the array. The problem here is how i should create the size of the array? is it a variable that define or defined by the programmer and I should allow the link between the array and the size.
