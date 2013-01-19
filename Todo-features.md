This page contains all the features that Eve aims to support.

* OOP Constructors. Constructors can be functions or procedures, for example, if a class contains dynamic variables, that should be allocated, but not enough memory space, it will return false or 0:
```cpp
class tPlayer
    str name;
    int level;
    func bool __init__(str n, int l)        
        if (name = strdup(n)) == NULL then
             return false;    
        end
        level = l;
        return true;
    end
    proc Delete
        free(name);
    end
end

func int main
   tPlayer P1 = new("Gamer002", 99);
   P1.Delete;
   return 0;
end
```
Constructors' name must be `__init__`. If no method is defined with such name, the compiler will auto generate one, to comply with the `new` keyword, which is a function that requires the same parameters as the constructor. The generated constructor (called default constructor) does nothing at all. Destructors' name is usually `Delete` but it's up to the programmer, as the compiler does not destroy the instances automatically, the programmer should do that after he finishes using the instances.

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

* `when` satement:
```cpp
when
  myValue == 1 do
    printf("myvalue = 1.\n");
  end
  myValue == 2 do
    printf("myvalue = 2.\n");
  end
  myValue == 3 do
    printf("myvalue = 3.\n");
  end
end
```
