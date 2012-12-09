Eve aims to be an object oriented  language. 
This feature is not implemented yet, but this is how it should be like:
```cpp
import types, io;

class Int
   # "key" keyword, to indicate what is the primary variable of this class. 
   key int val;
   # Initializer
   proc __init__(int x)
      val = x;
   end

   func abs
      if val > 0 then
         return val;
      else
         return -val;
      end
   end
end

func int main
   Int x(1);
   x = 2;
   # Because val is the  key variable, this is like x.val = 2;
   printf("%d\n", x.abs);
   return 0;
end
```
Advanced:
```cpp
# How to create dynamic arrays in OOP mode.
class Array (myType, myType2)
   myType Arr;
   int size;
   proc __init__
      Arr = nil;
      size = 0;
      # Empty array 
   end

   func myType get(int index)
      return Arr[index];
   end

   proc set(int index, myType2 val)
      if index > size then
         size = index;
      end

      Arr[index] = val;
   end
end

type pint is ^ int;

func int main
   Array(pint, int) x;
   return 0;
end
```