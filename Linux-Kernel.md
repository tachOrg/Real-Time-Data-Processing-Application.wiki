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
* See dmesg live with `dmesg -wH`
* Log file(e.g. /var/log/mesages) has kernel messages and more
* tail -f /var/log/messages can be handy
* Use `tail -f /var/log/kern.log` to view kernel events live
* View systemd, kernel and journal logs with `journalctl -t kernel`

## Virtual Filesystems
* the `proc` and `sysfs` filesystems are virtual filesystems
* their contents are not stored on disk
* each file and directory entry has an associated function in the kernel that produces the contents on demand

### proc Process Info
* the proc filesystems is mounted on `/proc` at boot
* `proc` gets its name from "process"
* `proc` contains lots of process info and lots more
* kernel tunable variables are an important part of `proc`
* each process has a directory named with its PID
* it has info on memory, program, files and lots more
* hundreds of files and directories per process
* threads have entries under the directory "task"
* Example
```
pmora@ubuntu-22:/boot$ ps -l
F S   UID     PID    PPID  C PRI  NI ADDR SZ WCHAN  TTY          TIME CMD
0 S  1000    5325    5297  0  80   0 -  5037 do_wai pts/0    00:00:00 bash
0 R  1000   79753    5325  0  80   0 -  5404 -      pts/0    00:00:00 ps
pmora@ubuntu-22:/boot$ cd /proc/5325
pmora@ubuntu-22:/proc/5325$
```

### /sys
* the sysfs filesystem is mounted on `/sys` at boot
* `sysfs` is for "kernel objetct" info
* in particular, it is hardware info

### tty
* print device for your window
```
pmora@ubuntu-22:/proc/5325/fd$ tty
/dev/pts/0
```

### free
* print free RAM

### see meminfo process
```
➜  ~ head /proc/meminfo
MemTotal:       16218436 kB
MemFree:        14497676 kB
MemAvailable:   15365420 kB
Buffers:          152600 kB
Cached:           920084 kB
SwapCached:            0 kB
Active:           475968 kB
Inactive:         798160 kB
Active(anon):       2568 kB
Inactive(anon):   187116 kB
```

### trace system calls and signals
```
strace

➜  ~ strace date |& grep read
read(3, "\177ELF\2\1\1\3\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0@>\2\0\0\0\0\0"..., 832) = 832
read(3, "TZif2\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\3\0\0\0\3\0\0\0\0"..., 4096) = 292
read(3, "TZif2\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\3\0\0\0\3\0\0\0\0"..., 4096) = 167
```

## GRUB

* GRUB comes after POST and the BIOS
* GRUB is installed in a special place on disk
* GRUB loads the kernel, initial root filesystem, sets up the kernel command line and then transfers control to the kernel
* Can be interrupted and you can interact with it

### Configuring GRUB

* `grub.conf`
* `/etc/default/grub`
* `/etc/grub.d`

### Initial Root filesystem

* Frequently start up by mounting a filesystem from RAM. The filesystem that contains `/` is called the root file system
* Initial RAM disk or RAM filesystem(`initrd`) is used to provide drivers and support for mounting the system's real root file system
* `initrd` has an `init` program that the kernel runs first
* WHen the `init` from the `initrd` terminates, the Linux kernel starts init again, but this time from the real filesystem, which is commonly on disk
* Historically that program was called `init`. Now `init` may be a link to `systemd`
* the process is responsible for starting up system services such as `daemons` like a web server
```
pmora@ubuntu-22:~$ which init
/usr/sbin/init
pmora@ubuntu-22:~$ ls -l /usr/sbin/init
lrwxrwxrwx 1 root root 20 mar  2 06:58 /usr/sbin/init -> /lib/systemd/systemd
pmora@ubuntu-22:~$ file /lib/systemd/systemd
/lib/systemd/systemd: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=60be22f08f4e333e0741e8b3dd2ec244a64938ea, for GNU/Linux 3.2.0, stripped
```

### System Services
* `systemd` service files are under the `/etc/systemd/system`


## LKM (Linux Kernel Modules)

* An object file with a `.ko` suffix
* Contains code to run in kernel space
* Dynamically adds functionality to the kernel
* Should be written in C and compiled for a particular kernel version - not binary compatible with other kernels
* Modules are installed into a directory under `/lib/modules` with each installed kernel version having its own directory
* The modules are organized in different subdirectories under the kernel version
* There are also `config` files
* Module files can be in any directory, but the mod probe utility is designed to look under `/lib/modules/'uname -r'`
* list modules loaded chronologically `lsmod`
* remove a module with `rmmod`
* module info `modinfo`
* load a module `insmod`
