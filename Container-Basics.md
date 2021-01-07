# Encrypted Disks and Containers

## Bitlocker

- Since Windows 7
- Default Windows disk encryption
  - Disabled by default
- Using VHD
  - VHD is supported by Windows
  - Add the VHD in Disk Management
    - Action \&gt; Attach VHD \&gt; Select drive \&gt; Read-only
  - When attached will show up as BitLocker Encrypted
    - Need to provide password to unlock it
  - Right click on any disk in Windows \&gt; Turn on Bitlocker \&gt; Enter password \&gt; Next \&gt; Encrypts drive and gives you recovery key
    - Password for demo is &#39;password&#39;
  - Create VHD \&gt; Disk size \&gt; Add partition \&gt; Once available right click and Bitlocker encrypt
- Typical forensics image format is E01 or dd
  - Windows cant read that
- When decrypted, can pull it up in FTK
  - Add evidence \&gt; Physical drive \&gt; Probably named virtual disk \&gt; Will be seen as encrypted
    - FVE-FS in hex \&gt; Bitlocker encrypted
  - Add evidence \&gt; Logical drive \&gt; Drive name \&gt; Will be seen as unencrypted
- Encase
  - Windows Explorer \&gt; Eject
  - If this was an E01 \&gt; Would not have been able to mount it in Windows

      - FTK would show encrypted volume only
  - In Encase with VHD
    - Encrypted
  - Rescanning in Encase
    - Shows Volume identifier
    - Recovery ID
    - Recovery key can be fed to it
    - Can give it the password
      - Due to a bug, EnCase will not work with it
      - Neither will FTK
        - Does not support encryption
      - Axiom and Autopsy will also fail
      - No forensics tools support Bitlocker drives
- Examining it in Linux
  - Pull into Linux VM
  - Tool called DisLocker
    - Decrypts the blocks on disk
    - Uses the FUSE framework to make it available
  - Bug in newest version git clone it
  - Install git and dependencies
  - Git clone [https://githib.com/Aorimn/dislocker](https://githib.com/Aorimn/dislocker)
  - cmake .
  - Make
    - Compiles everything
  - Sudo make install
    - Takes complied programs and puts them in the common library paths
- Dislocker installed
  - Dislocker -h
  - Need sudo to mount image
    - Sudo dislocker -r -V -O 65536 (whatever the offset is) bitlockervolume.vhd -upasswordofvolume – mountpoint/
    - -r – Read only
    - -V – volume you&#39;re loading
    - -o – Offset in bytes of partition
      - fdisk -l (image name)
        - Sector start \* 512
    - -u – No space between decryption password
- Confirm if mounted
  - Mount command
  - Sudo ls -al mountpointfolder
  - Dislocker provides you a virtual file
    - Represents the dd image of the unencrypted volume
- Mounting process is virtual and you do not actually have a file on disk
  - Virtual view of disk provided by FUSE driver
  - When you access the sectors inside the file
    - Dislocker decrypts the sectors on the fly to make available
- Mount the unencrypted volume back to another folder
  - Sudo mount mountpoint/dislocker-file mountpoint2
  - Mounting unencrypted dd image to see files
  - Need to explore the drive as root since it was mounted as root
- In the homework
  - Provided with a bitlocker encrypted disk image
  - Password provided
  - Task
    - Decrypt bitlocker disk
    - Verify the disk
    - Make report on whats in the disk
    - Client can&#39;t tell you whats in the disk
    - Create formal report
      - What was the disk used for
      - Whats useful to know

## Container Lecture

What is a container?

- Technology for packaging and running Windows or Linux applications across diverse environments on-premises and in the cloud
- Standardized unit of software that packages code and its dependencies into one standardized unit that can run reliably across units
- Start and stop quickly which makes them ideal for apps that need to rapidly change and adapt on demand
- Lightweight in nature

Why do we need them?

- Different apps may require conflicting libraries to be installed and not work together -\&gt; Isolation required
  - Word 2019 and Word 2016 needed
    - Cant do that normally
  - Forensics tool that needed the iTunes library to connect to the phone
    - Specific version that&#39;s 2 versions older than the most current one
    - Install the new or old one, but becomes an issue for my iPhone
- Containerize the two versions of apps you need
- Virtual environment is the same in theory where they can isolate programs and libraries

Containers vs VMs

- VM runs on top of a hypervisor
  - Emulates hardware
  - Guest OS can be installed
  - Between app in guest there are multiple layers like guest OS, hypervisor, host OS
- Containers run as a process on top of the OS
  - Near-native performance
  - Very little footprint
  - High number of containers can be packed in the physical machine
  - Containers run on the host OS

Most popular container technology

- Docker

Docker Components

- Docker Engine
  - Client-server app
  - Open source
  - Three major components
    - Server which is a type of long-running program called a daemon (dockerd)
    - REST API which specifies the interfaces that program can use to talk to the daemon and instruct it what to do
    - Command line interface client (docker command)
  - Virtualizes the components for the container
    - Networking
      - Manages
    - Container
      - Manages
    - Image
      - Manages
    - Data volumes
      - Manages
- Components and Architecture
  - Uses client-server architecture
  - Client talks to the daemon
    - Does the heavy lifting of building, running, and distributing the container
  - For forensics we just care about storage
  - Client – Commands like start a container
  - Host – Daemons, containers, images
  - Registry – Online component to download stuff from
- Containers and Images
  - Container is a virtualized run-time environment to isolate apps from the underlying system
  - Compact, portable units where you can start an app quickly and easily
  - Image
    - Provides files/folders and is the baseline filesystem
    - Images can exist without containers
    - Containers need an image to run
      - Dependent on images to construct the environment and run an app
    - Image is an ISO and a container is a VM that boots from an ISO for simplicity
    - ISO is read only but the VM can be changed

Installing Docker

- Follow website instructions
- Hello-world command downloads an image
  - Downloads the image and runs in a container
  - 1 file in container for testing to confirm installation

Basic Docker Operations

- Link the link
- Ls -a
  - All containers even those that are dead
- Ls
  - Running containers
- Image ls
  - List image
  - Info
    - Details about the installation
    - Default Docker root directory
      - /var/lib/docker
    - Files stored under image and overlay2
  - Docker does not delete files
    - Create a new file and leave the old file in the same spot
    - Recreates the view

The Docker Filesystem

- Filesystem the container operates in
- The filesystem
  - Overlay filesystem manages this
    - Files/folders within the base image are never altered
    - All changes are captured in other files called layers on disk and a virtual view is created for the container when the filesystem is mounted and used
  - Aufs or overlayfs is used
  - OverlayFS layers two directories on a single Linux host and presents them as a single directory
    - Directories are called layers
    - Unification process – union mount
  -
- Preservation of Docker container filesystem
  - Recreate the merged view by recombining the various layers
    - Counter mount view
    - What the counter sees
  - Easiest to do this live
    - Mounting container as read-only using OverlaysFS or auFS
    - Creating a full copy of the root folder
  - Docker Explorer on GitHub
    - Live offline filesystems
    - Computer with Docker is running
    - Interacts with containers dead or alive
  - Full dead box
    - Docker Forensics Toolkit
    - Post mortem examination