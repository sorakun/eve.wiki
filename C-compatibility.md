### Calling C functions from Eve.
Since Eve compiles to C, it's possible to use C functions from Eve. 
This is how it works:

```cpp
import types;
cdef proc printf(str format, ...) from stdio;

func int main
   printf("Hello, world!\n");
end
```
Simply, by using the keyword ```cdef``` and then the procedure or the function declaration, with the desired paramters. For unlimited/undefined paramters simple type `...`. The keyword ```from``` will let the compiler know the source file of the imported function. It's optional in other statements, in which the imported module belongs to a same file, from which another module was already imported.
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

This will prevent the user from giving strange parameters, however the user still always able to call ```scanf``` and give it wrong parameters, which will generate an error during the second compilation phase (the C compiler). 

It's also possible to include a C file, that will be compiled along with the generated C code, and you can use the functions inside that file, by using the same technique (cdef).
Example:

```cpp
cimport "myfile.c";

func int myfunc(int x)
  return mycfunc(x);
end
```

Notice:
cimport covers C files, DLLs and Object files.