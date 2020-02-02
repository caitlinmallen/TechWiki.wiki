File Concepts and Types
-------------
**Everything is a file in Linux.**
Typing on a keyboard? The system is reading from a file. Writing to the hard disk? You are writing to a file. Storing backups on a tape device? Also writing on a file. The architecture for the Linux operating system is based around everything being a file. 

### File Types
Seven types of files are supported 
  * Simple File
  * Directory
  * Symbolic, soft-link
  * Socket
  * Named Pipe (FIFO)
  * Char and Block 
    * Character device and block device

### Differences Between Devices
**Block Devices**
  * Data moves to and from them, occurring in blocks
  * These devices support attributes like buffering and random access behavior
    * Examples of these devices are hard drives, CD-ROMs, and RAM
**Character Devices**
  * These devices are not a physically-addressable media
    * Examples of these devices are serial ports and tape devices
  * Data is streamed character by character on these devices

### Inodes
**A data structure on the Linux filesystem**
  * Stores information about file and data 
    * Metadata of a Linux file 
  * Allows for the efficient use of the file by the filesystem
  * Extended Filesystems in Linux (ext2, ext3, ext4) maintain an array of these inodes called an inode table
    * The inode table list all files located in that file system, and assign each file an inode number, a unique identifying number
  * Inodes store 
    * File type
    * Permissions to that file
    * Link count for hard-links relative to the inode
    * User ID for owner of the file
    * Group ID of owner of the file
    * Size of the file or the major/minor number for some special files
    * Time stamp for access time, modification time, and change time (inode time)
    * Attributes of the file
    * Access control list of permissions for special users/groups
    * Link to location of the file 
    * Other metadata that is available
  * stat [file name] can be used to display the inode data 

### File Permissions
The chmod command is an important command in changing file permissions, it is able to change specific permissions for users, group, and others, or change all permissions at once
  * Uses numbers in octal to accumulate for each permission 
    * Execute - x = 1
    * Write - w = 2
    * Read - r = 4
  * Changing permissions keys: 
    * Users - u
    * Groups - g 
    * Others - o
    * Add - +
    * Remove - -
    * Read - r 
    * Write - w 
    * Execute - x 
    * Ex. chmod ugo+rw .login