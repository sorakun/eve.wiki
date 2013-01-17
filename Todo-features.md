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
* `property`, `read` and `write` keyword. 
Classes can contain properties as part of their fields list. A property acts like a normal field, i.e. its value can be retrieved or set, but it allows to redirect the access of the field through functions and procedures. They provide a means to associate an action with an assignment of or a reading from a class ’field’. This allows e.g. checking that a value is valid when assigning, or, when reading, it allows to construct the value on the fly. Moreover, properties can be read-only or write only.
```cpp
class tPlayer
   func int getLevel;
   proc setLevel(int lvl);

   property Level read getLevel write setLevel;
end

func int tPlayer.getLevel
   return self->Level;
end

proc tPlayer.setLevel(int lvl)
   if lvl > 0 then
      self->Level = lvl;
   else
      printf("Error!\n");
   end
end

func int main
   tPlayer npc;
   npc.Level = 3;
   #same as npc.setLevel(-3), which means
   npc.Level = -1;
   #Will print an error.
   return 0;
end
```
* `use .. as ` keyword.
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