# RAID

### Problems with Hard Disks

- Slow access times
- Prone to failure

### Redundant Array of Independent (or inexpensive) Disks

- RAID
- Many levels of redundancy
- Will see in the future of IT and forensics careers
- Common for servers to have RAIDed backend storage

### RAID 0

- Data split into blocks/stripes
- Takes data and splits it in half
  - One half goes on one disk and the other half goes on the other disk
  - Parallel processing
  - Example not based in reality
    - Disk has read/write speed of 100mb/s
    - Writing file that is 400mb -\&gt; Takes 4 seconds
    - With RAID 0, since it is split in half, it only takes 2 seconds since it will also be split
  - In real life, data is divided into stripe size and block size
  - Data gets broken into blocks that is divided across each disk
    - Stripes/ Striping data/ Striped
- No redundancy
  - If you lose one disk, you lose half the data
- No error checking
- Increased speed of read/write performance
- You can add as many disks as you want, still no redundancy just increases speed in theory
- Requires 2 disks minimum
- Effective logical capacity is same as total storage
  - Nothing used for redundancy

### RAID 1

- Known as mirroring
  - Exact same data on each disk
  - Cloned disk
- Minimum 2 disks
- Redundancy (if they are the same)
- If they are different, it means theres a bad disk
- Error checking?
  - It says there is an error but wont tell you where
- Effective logical capacity is the size of the smallest disk
  - The rest of the space is used for redundancy

### RAID 2

- RAID 2,3,4 not used anymore
- Minimum 3 disks
  - 2 data disks
  - 1 for error checking and correction code (ECC)
- ECC allows you to detect and correct errors
  - Can recreate lost data using a formula
- Stripes data across 3 or more disks at the bit level
  - Stupid
- All disks had to be spinning in unison
- Required way too many error correction disks

### RAID 3

- Replaced RAID 2 and had less disks
- Minimum of 3 disks
  - 2 data
  - 1 Parity disk
    - Not ECC
    - ECC now embedded in all modern hard drives (Hamming codes)

### RAID Parity

- RAID 2 uses Hamming Codes
  - Used by default as ECC in drives today
- Most other RAID types use XOR
  - A XOR B = C
  - B XOR C = A
  - C XOR A = B
  - TLDR If you have any two, you can recreate the 3rd one
    - Natural encryption algorithm and used in the heart of many algorithms
      - A is plain text
      - XOR is the encryption algorithm
      - B is the key
      - C is the recreation of the plain text
    - Works with any number of inputs
      - 5 variables
      - A^B^C^D^E=F
      - If any variable goes missing, you can recreate it by XORing the rest

### RAID 3

- Stripes data at the byte level
- Single hard drive is added as a parity (fault tolerance)
  - Only need a single parity disk
- All disks spinning in unison
- Not as FAST as RAID 0
- Not used anymore

### RAID 4

- Looks the same as RAID 3
- Data striped across disks and parity disk
- Uses block level striping across at least 3 disks
  - Can set block size
- Fault tolerance
- Parity disks get more read/writes than the actual disks
  - Parity disk dies first
  - File 6kb with 2kb stripe size
  - If you edit the last few bytes of the file so only one disk is edited, it will be the only one written to
  - But parity file needs to be changed

### RAID 5

- Same as RAID 4
- Distributed parity
- No dedicated parity disk and distributed among all disks
- Enterprise servers most likely running this
- Block levels stripping across three disks
- Not as fast as RAID 0
- Most common RAID configuration
- Can handle only the loss of one drive since theres one parity for each block

### RAID 6

- Fixes the issue of only one disk going bad
- Adds the capacity to withstand the failure of one disk
  - Can lose up to two disks at the same time
- Double distributed parity
- Good choice for high availability systems
- Not commonly seen
  - RAID 6 doesn&#39;t increase speed just redundancy
  - Two hard drives being lost at once is uncommon
    - Power issue like high voltage surge and all drives get shorted

## Software vs Hardware

- RAID can be implemented in both
  - RAID in motherboard or separate RAID card for server
- Software
  - Implemented by OS
  - Uses CPU cycles for processing
  - Hardware independent

## Can combine IDE, SATA, and SCSI

    - A lot more flexible with what needs to be used
- Hardware
  - Implemented by separate hardware
  - Own processor, does not use the CPU
    - Increased performance
  - Not flexible on hardware requirements
    - Only want to operate on one specific set of hardware

## Implementing RAID on Windows

- Disk Management \&gt; Right click on disk \&gt; Make a volume
- Right click on volume \&gt; Add mirror (RAID 1)
  - Converts disk to dynamic disk type
- Striped Volume (RAID 0)

## Non-RAID Architectures

- JBOD (Just a bunch of disks)
  - Non span volumes
- Logically combine these as a single disk
  - Spanned volume in Windows software RAID

## SAN

- Storage area network
  - Fast network based storage system
  - Commonly linked via fiber channel
  - Contemporary deployments including iSCSI
  - Only seen at large corporations who like to spend a lot of money

## NAS

- Network attached storage
  - Consumer grade
  - Cost effective storage solution
  - Plug in the device and it works
  - Commonly has RAID configured/capable systems
  - Basically can plug this into router and have a file storage server

## SAN vs NAS

### SAN

- Expensive
- Complex
- High bandwidth
- Protocols iSCSI or fiber channel
- Block level device access

### NAS

- Cheap
- Plug n play
- Low bandwidth
- Protocols CIFs (SMB) or NFS
- No block level device access