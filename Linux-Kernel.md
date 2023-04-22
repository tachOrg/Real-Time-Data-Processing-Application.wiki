The Kernel is a program
* Often with a name like `vmlinuz-<KERNEL-VERSION>`
* Loaded with a boot loader called GRUB
* Has command line params

Which Kernel I have booted on?
`$ uname -r`

Size of kernel
`$ ls -l vmlinuz-<KERNEL-VERSION>`

## The Software Layers to and from Hardware

* Application call functions in libraries. Some of these functions invoke kernel system calls.
* Some system calls interact with hardware

### Commands for hardware info

* `lshw` and `lspci`
* `lsusb` and `lsbk`
* `lscpu` and `lsdev`

### Commands for hardware control and config

* `hdparm`
* `inb` and `outb`
* `setpci`

### System calls
* functions implemented by the kernel and meant to be called from user space
* There are about 300
* They are called through the standard library (e.g. `libc`)
* Standard library uses architecture dependent means to invoke the system call mechanism

### Read messages from the kernel
* printk() is the kernel's function for code to print messages. It's like C's printf()
* It is sent to RAM buffer and the system console
* Logging daemon may send to file or elsewhere
* `dmesg` shows RAM buffer message from kernel
* Log file(e.g. /var/log/mesages) has kernel messages and more
* tail -f /var/log/messages can be handy
* view systemd, kernel and journal logs with `journalctl -t kernel`

## Virtual Filesystems
* the `proc` and `sysfs` filesystems are virtual filesystems
* their contents are not stored on disk
* each file and directory entry has an associated function in the kernel that produces the contents on demand

### proc
* the proc filesystems is mounted on `/proc` at boot
* `proc` gets its name from "process"
* `proc` contains lots of process info and lots more
* kernel tunable variables are an important part of `proc`