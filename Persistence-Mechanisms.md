# Malware Persistence Mechanisms

## Common Autostart Locations

- Registry
  - Many locations
    - Autoruns runs inside most of them
  - Most common
    - HKLM or HKCU
      - Malware is typically put in these locations so it starts on startup
        - \Software\Microsoft\Windows\CurrentVersion\Run
        - \Software\Microsoft\Windows\CurrentVersion\RunOnce
- Filesystem
  - \&lt;Profile\&gt;\AppData\Roaming\Microsoft\Windows\StartMenu\Programs\Startup
- AutoRuns will help show you all the autostart locations and whats in them

## Install as a Service

- Create new service that looks real
  - Svchost1 or svcghost
    - Real svchost helps run services
  - Bluetoothd
  - Upnp
  - Dnsservice
- The services will run from an untraditional location
- Moidy ImagePath or ServiceDLL of unused service
  - Services like &#39;Distributed Linked Tracking&#39; are not essential and not likely to be detected if disabled
  - DLLs cannot be run by themselves and need an executable

## DLL Search Order Hijack

- Taking advantage of how apps need DLLs
- Windows searches for it in this order to locate a DLL and load it
  - Why its called search order hijacking
  - Search memory
    - If in memory, calls it and uses it
  - Known DLLs in the registry and loaded into memory
  - Goes to the disk
  - Searches for application&#39;s directory
  - System&#39;s directory in System32
  - 16-bit system directory in System
  - Windows directory in C:\Windows
  - Search current directory
  - Directories in %PATH%
- Hijack by placing malicious DLL in the right location
  - Placing a shell extension in the DLL in the same folders
  - Will load the malicious DLL instead of the legit one
    - App directory is searched before the system32 directory
  - Make a proxy DLL

## Others

- Modify userinit key
  - KEY\_LOCAL\_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Userinit\userinit.exe, malware.exe
  - Loads explorer.exe then kills itself
- Registry FLL to start with Winlogon
- As a scheduled task

## Hijacking Extension handlers

- Change what happens when file of a specific extension is double-clicked

## DLL Injection

- DLL injection could be achieved using the basic steps below
  - Get handle to open the victim process
  - Allocate memory inside the victim process VAS
    - VAS Size – 4GB for 32-bit process
    - Virtual address space
  - Write the DLL code into the VAS of the victim process
  - Command victim process to execute malicious DLL code