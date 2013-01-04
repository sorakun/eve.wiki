_Structs acts just like classes with no methodes. That's why structs can be created via keyword "class"._

Eve provide basic object programming features.
* Currently Eve does not support constructors and destructors.
* Encapsulation is being implemented.
* Inheritance is being implemented.
Classes can be created using `class` keyword.

```cpp
import io, types;

class Player
   str name;
   int level;
   
   proc Show
      printf("Player: %s is level %d.\n", self->name, self->level);
   end
end

func int main
   Player p1;
   p1.name = "King";
   p1.level = 3;
   p1.Show;
   return 0;
end
```
Eve also comes with a new feature called **Key**.
A key is a variables that belongs to a class, and can be assigned directly without need to access it using the `.`/`->`:

```cpp
import io, types;

class Int
   key int value;
   func int abs
     if self->value >= 0 then
        return self->value;
     else
        return - self->value;
     end
   end

   proc show
      printf("%d\n", self->value);
   end
end

func int main
  Int x = -3;
  Int y = x.abs;
  x.show;
  y.show;
end
```
Also it's possible to separate method's header and body, just like with normal functions/procedure: 
```cpp
import io, types;

class Console
   proc Print(str x);
end

proc Console.Print(str x)
   printf("%s\n", x);
end

func int main
  Console C;
  C.Print("Hello, World!");
end
```