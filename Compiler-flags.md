### Eve compiler flags.
Eve can be used as interpreted or compiled language. 
The choice is up to the programmer, to provide the source code to his users, or the binaries.
Eve accepts the following compiler flags:

* `-r [filename]`: Compile and interpret the source code. It takes as argument only one file.
* `-c [filename]`: Compile and generate a binary file.
* `-p [newfilename]`: This one should be used after the `-c` flag, as it changes the binary file's name to one given as parameter.
*  `-w`: Disable warnings. This one is more suitable in compiled mode, because in interpreter mode, it confuses between the program's output, and the compiler's warnings. Better use it with `-r`.
* `-o` [type]: Specify the output type. Parameter should be one of these three: [`bin`: binary files, `dyn`: dynamic library, `obj`: object file].
* `-l [lib]: Include a C static library.`

***

In most of the cases you would probably need to use either `-c` or `-r`:
Quick run:
```
$eve -r example01.eve
```
with warnings disabled:
```
$eve -w -r example01.eve
```
Compile file
```
$eve -c example01.eve
```
This will generate a binary file called `example01` on linux or `example01.exe` on windows.
```
$eve -c example01.eve -p myfile
```
This will generate a binary file called `myfile` on linux but on windows it wont add the binary extension `.exe`. You need to add it the output name.