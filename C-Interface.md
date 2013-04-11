### Calling C functions from Eve.
One of the very important features in Eve, is the fact that it can use existing C code and libraries.
On the other hand, this does not grant full control over C functions. That's why it is recommended to write a set of functions and procedures that control and checks data types before passing them to C functions.
***

```cpp
import types;
cdef proc printf(str format, ...) from stdio;

func int main
   printf("Hello, world!\n");
end
```
Simply, by using the keyword ```cdef``` and then the procedure or the function declaration, with the desired parameters. For unlimited/undefined paramters simple type `...`. The keyword ```from``` will let the compiler know the source file of the imported function. It's optional in other statements, in which the imported module belongs to a same file, from which another module was already imported.
Eve does not do any type checking imported C functions, this means that it's safer if you make more control on the functions parameter's by redefining them in Eve.
Here is an example

```cpp
cdef proc scanf(str format, ...) from stdio;

func int getInt
  int x;
  scanf("%d", @x);
  return x;
end
```

This will prevent the user from giving strange parameters, however the user still always able to call `scanf` and give it wrong parameters, which will generate an error during the second compilation phase (the C compiler). 

It's also possible to include a C file, that will be compiled along with the generated C code, and you can use the functions inside that file, by using the same technique (cdef).
Example:

```cpp
cimport "myfile.c";

func int myfunc(int x)
  return mycfunc(x);
end
```
`cimport` can import C files or libraries.
There is an important thing that we need to mention, which is that Eve type checking system is more stronger than C, which means it wont allow you to use the C `malloc` style, and eve does not support casts. There are some data types that Eve does not support by default, such as the C `FILE*`. In such case we will import that data type from C, and use it in Eve:
```cpp
ctype FILE;
type pFILE is ^ FILE;
```
and then by importing all the file i/o functions, we can write/read files.
