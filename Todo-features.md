This page contains all the features that Eve aims to support.

* Class extending (Inheritance)
In eve, Inheritance is class extending. A Class can extending one or many other classes, having the same properties and method of what it extends.
```cpp
class tAnimal
   str name;
   int weight;
   virtual proc say;
end

class tDog extends tAnimal
    proc say
       printf("Hou!\n");
    end
end

class tCat extends tAnimal
    proc say
       printf("Meow!\n");
    end
end

class tFish extends tAnimal
    disabled proc say;
end
```
Creating a virtual function will make the entire class abstract. Virtual functions can not be ignored, they should be either implemented, or dropped. This is an example in which animals can have sound, and others can't. So we can not force the `tFish` class to have a sound, that's why we disable the `say` method.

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
