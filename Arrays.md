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