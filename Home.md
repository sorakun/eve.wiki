# Welcome to Eve wiki!
Hello, world!
```cpp
import io;

func int main
  printf("Hello, world!\n");
  return 0;
end
```
and then
```bash
$ eve -r hello_world.eve
#or
$ eve -c hello_world.eve
$ ./hello_world
```
Eve is a _general purpose_ programming language, inspired by the new modern languages.
Eve compiles to C first, which allow the programmer to benefit from existing C libraries and APIs to get his tasks done.
Eve implements the following features:
* Procedural (Imperative)
* Object Oriented Programming (Not purely).
* Exception handling.
* Memory allocation.
* Static typing.
* The language itself is safe, while interfacing with C is not!
* Integrated memory manager.
* A Run-time type information system (RTTI).
* Cross platform
* Free and open source!