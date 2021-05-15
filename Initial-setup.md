# Requirements:
- Platform: GNU/linux
- Root access
# Setup
First we need to install the project source code from terminal:<br />
`$ git clone https://github.com/GandelXIV/pidi-os/`<br />
We also need to go into the project directory using:<br />
`$ cd pidi-os/`<br />
Then we need to install build dependencies to be able to compile the source code into our OS image.<br />
Here is an example on Ubunut/Debian:<br />
`$ cat requirements.txt  # read requirements.txt`<br />
`$ sudo apt install make gcc nasm aqemu   # install dependencies`<br />
For Arch based distros:<br />
`$ cat requirements.txt  # read requirements.txt`<br />
`$ sudo pacman -S make gcc nasm qemu qemu-arch-extra   # install dependencies`<br />
# Building
Once we are done with the setup, we need to compile the kernel (transform the kernel source code into the os-image). <br />
`$ make`  <br />
Now that we have to os-image, we can run it using an emulator. I am going to use qemu for example. <br />
`$ qemu-system-i386 dist/os-image.bin`