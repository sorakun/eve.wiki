### Definition
In computer programming, an enumerated type (also called enumeration or enum, or factor in the R programming language, and a categorical variable in statistics) is a data type consisting of a set of named values called elements, members or enumerators of the type. The enumerator names are usually identifiers that behave as constants in the language. A variable that has been declared as having an enumerated type can be assigned any of the enumerators as a value. In other words, an enumerated type has values that are different from each other, and that can be compared and assigned, but which are not specified by the programmer as having any particular concrete representation in the computer's memory; compilers and interpreters can represent them arbitrarily. [http://en.wikipedia.org/wiki/Enumerated_type](http://en.wikipedia.org/wiki/Enumerated_type)

### Type definition

```cpp
type Color is enum 
   Red, Green, Yellow, Pink
end
```

### Usage

```cpp
type color is enum
  red, pink, yellow
end

func int main
	color col;
	int x;
	
	scanf("%d", @x);
	
	if  x == 1 then
		col = red;
	elif x == 2 then
		col = pink;
	else 
		col = yellow;
	end
	
	if col == yellow then
		printf("col = Yellow\n");
	elif col == red then
		printf("col = red\n");
	elif col == pink then
		printf("col = pink\n");
	end
end
```