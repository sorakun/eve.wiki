_Structs acts just like classes with no methodes. That's why structs can be created via keyword "class"._

Eve provide a high level object programming feature.
However eve does not aim to limit classes accessibility like C++ does (using public, private and protected). 
Example:
```cpp
import io, types;

class Player
   str name;
   int level;
   
   proc Show
      printf("Player: %s is level %d.\n", (^self).name, (^self).level);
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