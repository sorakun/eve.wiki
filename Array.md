### Array type defenition
Current version does not support direct variable definition, that's why, currently the programmer must define his own array types, as following:

```pas
type tab is array of int;
```

### Usage
Once the type has been defined, the programmer can use it to define variables.

```cpp
func int main
   tab arr;
end
```
### Exteding arrays
Eve supports only dynamic arrays. So even statically defined arrays (todo) can be extended as well. All this can be done using `setLength` procedure.

prototype:

```pas
proc setLength(^ Array, int);
```

Usage:

```pas
type tab is array of int;

func int main
   tab A;
   int x = 0;
   scanf("%d", @x);
   setLength(@A, x);
   int i;
   for i = 0 to x - 1 do
      scanf("%d", @(A:i));
   end
end
```