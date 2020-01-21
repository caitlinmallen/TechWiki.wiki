Boot Process
-------------
**6 Stages of Boot Process**
* BIOS
* MBR
* GRUB / GRUB Legacy
* GRUB2
* LILO/ELILO 
* Kernel
* Init 
* Runlevel

### BIOS
  * Stands for Basic Input/Output System
  * Performs system integrity checks
  * Searches, loads, and then executes the boot loader program
  * Searches for the program in the floppy, CD-ROM, or hard drive
    * Pressing F12 or F2 upon startup allows you to change the boot sequence
  * Once the boot loader program has been detected, it is loaded into memory and the BIOS hands off control of the boot loader

### MBR
  * Stands for Master Boot Record
  * Located on the first sector of the bootable disk
    * Typically located in /dev/hda or /dev/sda (dependent upon hardware)
  * Less than 512 bytes in size which are divided up into 3 components
    * The first 446 bytes are the Primary Boot Loader
    * The next 64 bytes are the Partition Table 
    * The final 2 bytes are the MBR Validation check
  * MBR contains information about GRUB/GRUB2/LILO
  * MBR loads and then executes the GRUB/GRUB2/LILO bootloader

### GRUB/GRUB Legacy
  * Stands for Grand Unified Bootloader
  * Can choose which kernel to execute if multiple kernels have been loaded onto the Linux system
    * Upon startup, a splash screen will appear for roughly 2 seconds, if no action is performed the default kernel will load that was specific in the GRUB configuration file
  * GRUB has knowledge of the file system, which LILO did not 
  * Configuration file is located at /boot/grub/grub.conf
  * Main menu contents are listed in /boot/grub/menu.lst
  * GRUB loads and executes the Kernel and initrd images 

### GRUB2
  * Replaced the original GRUB and is by default loaded into new Ubuntu 9.10 and later installs
  * GRUB2 configuration file is located at /boot/grub/grub.conf
    * /boot/grub/menu.lst no longer exists and menu contents are located in /boot/grub/grub.conf
  * update-grub will display all available Linux kernels on the system
  * Partition numbers begin at 1 instead of 0 (First device is still hd0 however)
    * /boot/grub/device.map shows designations for partitions
  *GRUB scripts are located in /etc/grub.d
  * Configurations are located in /etc/default/grub
  * Menus are able to be password protected, as well as the GRUB terminal. Password encryption is also a new feature 

### LILO/ELILO
  * Stands for Linux Loader
  * Development of LILO has been ceased as of December 2015, the boot loader is still used in many systems
  * After any kernel upgrade, LILO must be run or the device will be left in a potentially unbootable state
  * Configuration file is located at /etc/lilo.conf
  * When booting, LILO displays letters to show the stages of startup and indicates any startup issues
    * Nothing displayed: No part of LILO has been loaded
    * L: First stage of the bootloader has been loaded
    * LI: Second stage of the bootloader has been loaded
    * LIL: Second stage of bootloader has completed execution
      * If the bootloader stops here, there are media issues or a map file that was specified is having issues
    * LIL?: Second stage of bootloader is located at an incorrect address
    * LIL-: The descriptor table was corrupted
    * LILO: All parts of LILO have been successfully loaded

### Kernel
  * Mounts the root of a file system 
    * In GRUB/GRUB2 - Specified in grub.conf
  * This process is executed in /sbin/init
  * init is the first program to be executed by the Linux kernel, giving it a Process ID (PID) of 1
    * Can confirm by running Ps -ef | gre init 
  * initrd is a temporary root file system for the kernel, the real root file system will be mounted when the kernel is booted
    * This file contains necessary drivers to access hardware and partitions

### Init
  * /etc/inittab is the file that decides the runlevel 
  * The available runlevels on a Linux system are 
    * 0 - Halt
    * 1 - Single User Mode
    * 2 - Multiuser Mode without Networking
    * 3 - Multiuser Mode with Networking (Default for running a Linux server)
    * 4 - Undefined/User-Defined, hardly used
    * 5 - Multi User Mode with User Interface (Runlevel 3 + GUI, Standard Linux desktop environment)
    * 6 - Reboot
  *init identifies the default runlevel from /etc/inittab and will load all appropriate programs
    * grep initdefault /etc/inittab will identify the default runlevel
    * Do not set the runlevel to 0 or 6
  * Typically the default runlevel will be 3 or 5

### Runlevel
  * Identify the runlevel by running who -r 
  * To change the runlevel, run init [runlevel number]
  * The defaults for where runlevel programs are executed are listed here:
    * Run level 0 - /etc/rc.d/rc0.d/
    * Run level 1 - /etc/rc.d/rc1.d/
    * Run level 2 - /etc/rc.d/rc2.d/
    * Run level 3 - /etc/rc.d/rc3.d/
    * Run level 4 - /etc/rc.d/rc4.d/
    * Run level 5 - /etc/rc.d/rc5.d/
    * Run level 6 - /etc/rc.d/rc6.d/
  * Symbolic links between these are available directly in /etc
  * Under the /etc/rc.d/rc*.d/ directories, programs will start with either S or K
    * Ex. S12syslog is the syslog daemon with a sequence number of 12
