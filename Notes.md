# Notes taken when coding

*(Please remember that I follow [this](http://arjunsreedharan.org/post/82710718100/kernel-101-lets-write-a-kernel) tutorial)*

For the moment, the kernel built is only compatible with x86 architecture.

# Files

## kernel.asm

This is the entrypoint of the kernel. Those instructions are directly ran by the *bootloader*. Its main utility is to call the main function of the kernel. It is also here you can find the *MultiBoot Header* needed by the *bootloader* to load the kernel.

*Note : It is a specification required by some bootloader (like GRUB).*

It contains useful instructions used by the *linker* to create the *kernel binary*.

## kernel.c

It contains the main function of the kernel (**kmain**). For the current version, it contains 2 functions to clear the screen and write a string on it.

### Writing on the boot screen

The video memory start at address *0xb8000*. It is possible to directly write characters to the screen by writing a couple of byte. The first is the character to be printed and the second is the color code to print.

This color code is composed of 2 parts : the first for the background color and the last for the foreground color.
(*ex : writing 0xF0 as color code will print your text in black with a white background*)

## link.ld

This file is used by the linker (here the **ld** command) to create the kernel's binary. It calls the entrypoint of the produced binary (here the *start* symbol in the **kernel.asm** file) and define the location of each section in the memory. 

*Note that the kernel has to start at address 0x100000 of the memory*

# Questions

## Video buffer

To write something on the screen, I have to write in the memory at address **0xb8000**.

### Why this address ?

TO COMPLETE ...

### Is it the same, whatever architecture it runs on ?

TO COMPLETE ...