## How interrupts are working ?

**IRQ** stands for *Interrupt Request*.
**PIC** stands for *Programmable Interrupt Controller*.

They are signal send by the hardware to the processor to indicate that an event occurs.
This signal is received by the *PIC* to be converted into *system interrupt* and for the correct handler to be call.

## Keyboard interrupts

Each action to the keyboard raise an IRQ through the PIC which tells the CPU to stop doing anything. It leads to the kernel to define what to do with this action.

The keyboard use 2 I/O ports :
- `0x60` to send data (key pressed)
- `0x64` to send status
