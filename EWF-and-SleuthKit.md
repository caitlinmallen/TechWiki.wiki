# Libewf and Sleuthkit

So far used Linux to

- Probe disk and filesystem info
  - Fdisk
  - Lsblk
  - Losetup
  - Mount
- Set up new disks and partitions/wipe
- Mount a partition from a disk and browse contents
- Work on encrypted volumes and RAID disks
- Acquire evidence as a full disk/partition images with dd

## EWF Tools

- Sudo apt install ewf-tools
- Ewfverify
  - Will verify hash values for user for a certain file
- Ewfinfo
  - Gives info on E01 files
- Ewfacquire
  - Straight forward and acquires images
- Ewfmount
  - Mount an ewf image
  - Mkdir /temp/ewf
  - Sudo ewfmount file.e01 /mount/point
  - If you run mount if should show the mounted file
- Sudo fisk -l /mount/point/file and sudo ls -al /mount/point will show file info and directory info
- Mounting partitions
  - Sudo mount -o ro,offset=\&lt;start\*sector size\&gt; /file/tomount/ewf#

## Sleuth Kit

- Set of tools that wok with dd images and E01
- Can interpret partitions and file systems
  - Probe low level filesystem info
  - Recover deleted files based on data structures
    - Does not carve unallocated space, only undelete the files
- Sudo apt install sleuthkit
- Important commands to probe for partition info and metadata
  - Mmls, fls, fsstat
    - Mmls
      - Fdisk -l basically
      - Directly view the partition tables
      - Meta – Used by partition table
      - Unallocated data
      - Partitions also shown