# Kernel structure
- [kernel.c](https://github.com/GandelXIV/pidi-os/blob/main/kernel/kernel.c) : Contains the main() function 
- [kernel_entry.asm](https://github.com/GandelXIV/pidi-os/blob/main/kernel/kernel_entry.asm) : Calls the main() function :
- [config.h](https://github.com/GandelXIV/pidi-os/blob/main/kernel/config.h) : stores kernel configuration :
- [io](https://github.com/GandelXIV/pidi-os/blob/main/kernel/io.c) : Higher level Input/Output functions 
- [kmsg.c](https://github.com/GandelXIV/pidi-os/blob/main/kernel/kmsg.c) : Kernel announcement functions 
- [messages.h](https://github.com/GandelXIV/pidi-os/blob/main/kernel/messages.h) : Announcement messages
- [ksh](https://github.com/GandelXIV/pidi-os/blob/main/kernel/ksh.h) : Kernel shell interface 
- [mem.c](https://github.com/GandelXIV/pidi-os/blob/main/kernel/mem.c) : Memory allocation tools 