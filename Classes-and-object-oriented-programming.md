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
### Static members
A class can hold one or many static members or functions. They are both defined using `static` keyword. A static variable, is always the same on all instances of the class (or from the class it self). While a static method, can only manipulate other static methods or static members. Static methods/variables can be called from any instance of the class or from the class itself and it does the same thing. Static variables are to be initialized right away.

```
class Example
   static int v = 0;
   func Example init
      v = v + 1;
   end

   func static int getV
      return v;
   end
end
```

In this example, the static variable `v` represents the number of the instances of the class `Example`, because each time we create a new one, it will be incremented within the constructor.

### Packages
In eve, packages is just like a class, but all of its methods and variables are static. In other words, if you want to group a set of methods/variables within the same structure, a class wont be good enough, because you will need to make everything static, but inside a package, everything is static, so there is no need to mention the static keyword. An the package can also have its own data types. The package's utility is to help programmers group their libraries inside packages, so that once multiple libraries are used within the same application, the programmer wont face variables, methods or types within the same name. In other words, if the programmer is about to create a library, he will create a package and assemble everything there.

Example:
```java
package System
   proc print(String msg)
      printf("%s", msg.string);
   end

   proc println(String msg)
      printf("%s\n", msg.string);
   ned

   # Etc..
end

func int main
   System.println(new String("Good bye cruel world."));
end
```

### Assignment
Classes, can be assigned with values directly, using `{}` brackets, as the following example demonstrates:
Consider the following class:
```cpp
class Foo
   int a; 
   float b;
   String c;
end
```
You can assign it values, like the following
```cpp
Foo A = new Foo;
A = {Foo 13, 3.142, new String("Good bye cruel world.\n")};
```
And the first opened bracket must contain the type of the class in which the bracket value will be assigned.
You can also select few field to be assigned, and leave the other by default:
```cpp
Foo B = new Foo;
B = {Foo ?a 13, ?b 3.142};
```
Using the same previous class, assignment can be recursive, consider the following class:
```cpp
class Bar
   Foo A;
   String z;
   func Bar init
      self.A = new Foo;
      self.z = new String("");
   end
end
```
Assignment can be done like the following:
```cpp
Bar B = new Bar;
B = {Bar {Foo 13, 3.14, new String("Good bye cruel world.\n")}, new String("Forewell.\n")};
```