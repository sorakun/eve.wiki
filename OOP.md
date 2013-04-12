### Object Oriented Programming
As a high level programming language, eve implements object oriented programming. As eve was inspired from a wide variety of languages, eve OOP works as following:

```cpp
class Animal
   String name;
   int age;

   func Animal init(String name, int age)
      self.age = age;
      self.name = new String (name.string);
      return self;
   end
end
```

### Inheritance
Inheritance is a very important aspect of object oriented programming, however eve offers basic inheritance features, like the following:

```java
class Dog extends Animal
   String says;
   func Dog init(String name, int age, String says)
      self.super = new Animal (name, age);
      self.says = new String (says.string);
      return self;
   end

   proc say
      printf("%s!\n", says.string);
   end
end
```

### Encapsulation and properties
Eve does not truly supports encapsulation, because hiding variables can cause difficult code maintaining over time, but eve does supports properties:

```cpp
class Player
   proc setLevel(int level);
   func int getLevel;

   String name;
   int level reads getLevel writes setLevel;

   func Player init(String name, int level)
      self.level = level;
      self.name = new String (name.string);
      return self;
   end
end

func int Player.getLevel
   return self.level;
end

proc Player.setLevel(int level)
   if level > 0 then
      printf("Something went wrong!\n");
   else
      self.level = level;
   end
end
```

### Instances
After creating a class, you might want to create instances of it, store them in an array or any kind of structure. For that reason, we need to to use `is` keyword.

```cpp
class Player
   int level;
   String name;

   func Player init(String name, int level)
      self.name = new String (name.string);
      self.level = level;
      return self;
   end

   proc print
      printf("Player.\n");
   end
end

class NPC extends Player
   String msg;
   
   func NPC init(String name, String msg)
      self.msg = new String (msg.string);
      super(name, 0);
   end
   proc printNPC
      printf("NPC.\n");
   end
end

type APlayer is array of Players

func int main
   APlayer tab;
   setLength(@tab, 20);
   int i;
   for i = 0 to 20 do
      if i%2 == 0 then
         tab:i = new Player(new String ("Player"), i);
      else
            tab:i = new Player(new String ("NPC"), new String("NPC"));
      end
   end

   for i = 0 to 20 do
      if tab:i is Player then
         (tab:i).print;
      else
         (tab:i).printNPC;
      end
   end
end
```