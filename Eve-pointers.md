Since Eve aims to be safer, A pointer variable can only used as a reference to only one data. This means that the user can not create C like pointers. If the user would like to create a dynamic array, Eve supports them by default, and makes automatic allocations of these arrays, but the user need to free them manually.
This is how pointers can be defined:
```cpp
# A pointer to an integer.
type p2int is ^ int; 
func int main
  int y = 2;
  # allocate new variable
  p2int x = new; 
  p2int z = @y; 
  # z now points to y;
  ^z = 1;
  # y = 1
  return 0;
end
```