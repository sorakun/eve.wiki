This page contains all the features that Eve aims to support.

* OOP Constructors. Constructors can be functions or procedures, for example, if a class contains dynamic variables, that should be allocated, but not enough memory space, it will return false or 0:
```cpp
class tPlayer
    str name;
    int level;
    Date joinDate;
    
    func bool __init__(str n, int l, Date d)        
        if (name = strdup(n)) == NULL then
             return false;    
        end
        level = l;
        joinDate = d;
        
        return true;
    end
end
```

* `use .. as .. do` keyword.
Same as `with .. do` in Pascal.
It allows the programmer to replace a long variable name with a shorter one.
```cpp
use (myBigTable:30).getValue(0) as val
  val.out;
  val.Set(3);
  val.Update;
end
```
This will avoid you from writing 
```cpp
  (myBigTable:30).getValue(0).out;
  (myBigTable:30).getValue(0).Set(3);
  (myBigTable:30).getValue(0).Update;
```