### Calling C functions from Eve.
Since Eve compiles to C, it's possible to use C functions from Eve. 
This is how it works:

```cpp
cdef proc printf from stdio;

func int main
   printf("Hello, world!\n");
end
```
Simply, by using the keyword ```cdef``` and then the procedure or the function declaration, with no parameters. The keyword ```from``` will actually let the compiler know the source file of the imported function. It's optional in other statements, in which the imported module belongs to a same file, from which another module was already imported.
Eve does not do any type checking to C functions, this means that if you want to give more control on the functions parameter's you have to redefine it in Eve, by giving it as parameters the required values, that will be sent to the main C function.

Here is an example

```cpp
cdef proc scanf from stdio;

func int getInt
  int x;
  scanf("%d", @x);
  return x;
end
```

This will prevent the user from giving strange parameters, however the user still always able to call ```scanf``` and give it strange parameters, which will generate an error during the second compilation phase (the C compiler). 
