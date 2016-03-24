# Introduction

>A cross compiler is a compiler capable of creating executable code for a platform other than the one on which the compiler is running. 

It is very useful for kernel development because you may need to compile your kernel for a different architecture thant the one on which you are coding.

## Version of the Cross-Compiler built

**binutils v2.26**
**GCC v5.3.0**

## Dependancies

### GCC
You need to have *GCC* installed to compile your new cross-compiler. After the build *GCC* will be replaced by your cross-compiler.

You also need to download *GCC* sources to be compiled for your cross-compiler.

### Binutils
You need to download the *binutils* sources for your cross-compiler

### TexInfo
> Texinfo is the official documentation format of the GNU project.

It is used to generate documentation when building your cross-compiler.

### 

For building a cross-compiler, you need to get the sources of a certain number of packages :
+ binutils
+ GCC


# Links

+ https://en.wikipedia.org/wiki/Cross_compiler
+ http://wiki.osdev.org/GCC_Cross-Compiler
+ http://preshing.com/20141119/how-to-build-a-gcc-cross-compiler/