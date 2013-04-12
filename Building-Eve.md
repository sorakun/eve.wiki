### Deprecated.
In the past we used a code::blocks project file, but from now on, Eve uses CMAKE and make tools.

### Linux
All what you need is: 
1. GCC (should be already installed).
2. Git, to clone repository and stay updated to changes.
3. CMake, an open-source cross-platform system for build automation.
4. Make, determine automatically which pieces of a large program need to be compiled.
5. TCC library, you can download it from [http://download.savannah.gnu.org/releases/tinycc/tcc-0.9.25.tar.bz2](http://download.savannah.gnu.org/releases/tinycc/tcc-0.9.25.tar.bz2). We do need to version 0.9.25. 

To download all required tools (except tcc, should be downloaded manually):

```bash
$apt-get install cmake make git 
```
Once you download required tools, you should be able to compile TCC, just extract the archive, and cd in the extracted directory.

```bash
tcc-0.9.25 $./configure
tcc-0.9.25 $make
tcc-0.9.25 $sudo install
```

You are now ready to compile Eve. We need to download sources and compile them.

```bash
$git clone https://github.com/sorakun/Eve.git Eve
$cd Eve
$cmake ..
$make
```

If everything went fine (and should be fine you made no mistake or no required tool/library missing) you are able to run eve.
```bash
$./eve -r file.eve
```
### Windows
On windows you need the following tools:
1. MinGW Compiler [http://mingw.org](http://mingw.org)
2. Cmake [http://www.cmake.org/cmake/resources/software.html](http://www.cmake.org/cmake/resources/software.html)
3. Make for windows [http://gnuwin32.sourceforge.net/packages/make.htm](http://gnuwin32.sourceforge.net/packages/make.htm)
4. TCC library [http://download.savannah.gnu.org/releases/tinycc/tcc-0.9.25.tar.bz2](http://download.savannah.gnu.org/releases/tinycc/tcc-0.9.25.tar.bz2). We do need to version 0.9.25. 

How to compile, first of all, we need to add both cmake, make and gcc visible to your terminal. To do that we need to add them to your system PATH variable. If you know how to do it, you can skip the following part.

Press Start then left right on "Computer", and select "Properties".

![http://sorakun.kegtux.org/UPLOADS/step001.png](http://sorakun.kegtux.org/UPLOADS/step001.png)

Right after, in the left menu select "Advanced system settings". You should get such a window:

![http://sorakun.kegtux.org/UPLOADS/step002.png](http://sorakun.kegtux.org/UPLOADS/step002.png)

Then press "Environment Variables".

![http://sorakun.kegtux.org/UPLOADS/step003.png](http://sorakun.kegtux.org/UPLOADS/step003.png)

In the bottom container, look for variable called "PATH". Once you find it, press edit, you should not erase which is present there, we will just add new ones, and the separator is the ";" character (without quotes). So paste there the directory of both CMAKE (usually "C:\Program Files (x86)\CMake 2.8\bin" depends on your version/OS) make (usually "C:\Program Files (x86)\GnuWin32\bin") and mingw (Usually "C:\MinGW\bin"). 

Once all done, extract the TCC source code, there is a directory called "win32" containing a windows command file that will automatically compile tcc for windows. Once done, a sub directory will be created. It contain "libtcc.a" copy that file and paste it where the you extracted the Eve source code (in src\ directory), for the rest if the files we need them to be under the directory "src\build\runtime_lib", if it does not exist, create it. Now you are ready to compile eve, simply cd in eve extracted dir and:
```bash
> cd src
> mkdir build
> cd build
> cmake .. -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Debug
> make
```
The flag `-DCMAKE_BUILD_TYPE=Debug` is optional, if you would like to build a debug mode of eve.
If you get errors about CXX or CC, from cmake, this is due to environment variables as well.
Simply add to your environment variables two other ones:
* "CC" defined as "gcc"
* "CXX" defined as "g++"

Try to recompile, and then
```bash
> eve -r main.eve
```