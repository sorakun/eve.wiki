### Quick guide
Welcome to eve quick guide, we will help you get started with eve and show you how things should be done.

Eve is actually a mix of two parts, an Eve compiler and a C compiler. The eve compiler is the language it self, while the C compiler (Tiny C Compiler, often called tcc/TCC)is a third party tool that is included in eve. Eve takes care of the compilation phases, but the user need to know this for three reasons.

1. It's why we need to compile TCC and eve separately.
2. He should be aware that he can use his existing C code.
3. It's limited to Tiny C compiler limits (Like portability limits).

Let's start with compiling eve, and to do so, please refer to this page: [https://github.com/sorakun/Eve/wiki/Building-Eve](https://github.com/sorakun/Eve/wiki/Building-Eve)
Once eve compiled, you can start using it.
Eve is a procedural programming language, means your application can be a set of procedures/functions. Also the language is statically typed, means that data types are checked during compile-time phase, this is in order to guarantee that once the program has been compiled successfully, it's not likely to crash due to run time errors. Means the compiler will help you catch data type related errors.  
Eve also supports the new object oriented programming, which is more similar to Python and Java.
Eve can be both compiled or interpreted (this features comes from TCC).