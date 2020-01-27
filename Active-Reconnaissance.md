# Active Reconnaissance
### Scanning Goals
* Looking for specific systems and applications to target during step 2 (Vuln scanning) of the Pen Test method
  * By finding live hosts on the network
    * Ping scan or TCP/UDP scans
  * Finding open ports on those live hosts
    * TCP/UDP scans
  * Gathering additional information of IPS/IDS and firewalls
    * Examining results and outputs from the scans
  * NMAP is the tool that can do it all
### Finding Live Hosts: ICMP and Ping
* Enumerating live hosts is the next step after identifying
  * ICMP - Internet Control Message Protocol
    * Layer 4 Protocol -> Carried over IP at Layer 3
      * Health and maintenance protocol
      * Not intended to carry user data -> Just system messages
    * Ping is the most commonly used ICMP command
      * Ping sends:
        * ICMP Types 8, Code 0: Echo Request
        * Responses:
          * Type 0, Code 0: Echo Reply means Host is unreachable
          * Type 3s: Various Failure Messages
          * No Response: No connectivity to the target or network OR Router or target dropped the Echo Request
* Type 0(Echo reply) and Type 8 (Echo Request), play around with ICMP types if  ICMP seems to be blocked
* Can't find a host? -Pn switch will treat all hosts as online and help find any hosts
### Ping Sweep
* Scanning method using ICMP to look for live hosts across entire network 
  * Pros:
    * Simple and effective
  * Cons:
    * Noisy and obvious to system defenders
    * Many IPs and firewalls block ICMP
* Fping is a popular Ping Sweep tool (Included in Kali) 
### TCP/UDP Scanning
* If ICMP is blocked - Use it
  * Attempt to connect to systems using TCP and UDP to see if they respond
* Use NMAP
  * Pros:
    * More reliable and less noisy if you target specific well known TCP/UDP ports
  * Cons:
    * Slow, especially if testing many ports
### NMAP
* King of scanners according to “Hacking with Kali”
* Can determine
  * Active systems on target network
  * Listening ports
  * What service is on each port
  * Operating Systems
  * User credentials
### NMAP Command Structure
* Scanning options
  * Type of scan: TCP, ICMP, etc
  * Timining: How aggressive to scan
  * Targets: IP, Network, list of targets with the -iL flag
  * Output options: Formatting options
* _nmap -[Scanning option] -T[timing option] [IP Address] -o[Output option]_\
**Switch          Description**\
-sA                    ACK Scan\
-sF                    FIN Scan\
-sI                    IDLE Scan\
-sL                    DNS Scan (List scan)\
-sN                    NULL Scan\
-sO                    Protocol Scan\
-sP                    Ping Scan\
-sR                    RPC Scan\
-sS                    SYN Scan\
-sT                    TCP Connect Scan\
-sW                    Windows Scan\
-sX                    XMAS Scan\
-Pi                    ICMP Ping\
-Po                    No Ping\
-PS                    SYN Ping\
-PT                    TCP Scan
### NMAP Default Scan
* By default, NMAP does discovery with
  * An ICMP echo request
  * TCP SYN packet to 443
  * TCP ACK packet to 80
  * ICMP Timestamp request
* Only scans the thousand most commonly used ports
### NMAP SYN Scan
* -sS is the flag
  * Default scan option when no option is defined
  * Can be used intentionally when the -sS option is set
  * Initiates a TCP connection with the target but never completes the 3-way handshake 
    * Sends SYN but no ACK
### NMAP TCP Connect
* -sT is the flag
  * TCP connect scan can often be used to gather more information about the target than the stealth scan
    * Full TCP connection is made and 3 way handshake is completed
### NMAP UDP Scan
* -sU is the flag
* UDP Scans expect to receive replies back form tested ports that are closed
  * Packets sent to open UDP ports are not responded, but if the packet elicits a response then the port is being probed open
* If no response is received, the port could be opened or filtered
* Closed UDP ports can be identified by an ICMP response with a Type 3, Code 3 response (Port unreachable)
* Ports that are confirmed to be filtered will have an ICMP response of Type 3 with codes 1,2,9,10, or 13 
### NMAP Flag Scans
* Simple firewalls and IPs may block SYN packets
  * NMAP ACK, FIN, and XMAS scans are methods that set different flags in the TCP header to try and evade firewalls/IPs
    * -sF Fin scan
    * -s A
  * Based on the RFC implementation of TCP
    * Closed ports should respond with RST packets
    * Open ports wont respond at all
    * Can help figure out firewall rules
### NMAP Scan Types
* Full TCP Connect
* Half Open/SYN Scan
* XMAS Scan 
* FIN Scan
* NULL Scan
* ACK Scan
### NMAP Port Options
* -p Flag 
  * -p [Port range] (Only scan specific ports)
    * Individual port numbers
    * Ranges separated by hyphens (1-1023)
    * -p- is a shortcut to scan 1 through 65535
    * Commas can separate ports and ranges
* When scanning a combination of protocols
  * T: TCP
  * U: UDP
  * S: SCTP
  * P: IP Protocol
* This qualifier lasts until you specify another qualifier
  * Ex: -p U:53,111,137,T:21-24,80,139
### Host Discovery vs. Port Scanning
* Two goals of the recon stage:
  * Find Live Hosts
  * Figure out what ports/services are running
* Host Discovery with NMAP
  * By default, NMAP does discovery with
    * ICMP echo request
    * TCP SYN packet to port 443
    * TCP ACk packet to port 80
    * ICMP Timestamp request
  * Performs 1000 port scan
  * Has option to do host discovery with a full port scan 
    * -sn only send pings and a few TCP packets to see what hosts are available
  * Port Scan Only with NMAP
    * For efficiency, may be advised to do separate host and port scans
    * Perform port scans without discovery 
      * Use -Pn (No ping) flag
      * -sL (Use list of targets instead of discovery)
### ARP Ping-Host Discovery
* On the local subnet - nmap will do “ARP Pings”
  * ARP Converts IP to MAC Address
* “Who has 192.168.3.159”
  * “I do and heres my MAC Address”
* If system responds -> IP is up
* Only works in the same subnet -> ARP cannot cross the router
  * --disable-arp-ping if you don’t wanna have that happen
### NMAP Timing Options
* Anomaly-based Firewalls/IPs can block IP addresses if they are exceeding thresholds
  * May require more patient scans\
**Category      Time between packets **\
TO - Paranoid   5 minutes\
T1 - Sneaky     15 seconds\
T2 - Polite     1 second\
T3 - Normal     1 second\
T4 - Aggressive 500 milliseconds\
T5 - Insane     250 milliseconds

### NMAP Defaults
* Use NMAP without flags
  * SYN Scan
  * Normal timing
  * Standard output to terminal
  * 1000 most common ports
    * Uses /usr/share/nmap/nmap-services file
* Default ports may miss open ports not found in that file
### NMAP Service and Version Detection
* Identifying that a port is open is useful - but understanding what is running on it is more beneficial
  * Port 80 is usually HTTP but what about uncommonly used ports?
  * Services running on different ports than normal
* NMAP sends a version specific probe to open ports
* Can reveal information about a particular app and the version of it
* -sV flag does this 
### NMAP OS Fingerprinting
* Does remote OS detection using TCP/IP Stack fingerprinting
* Performs a ton of tests like
  * TCP initial sequence number sampling
  * TCP options support order
  * Initial window size check
* Nmap will compare the results to its nmap-os-db database 
  * More than 2,600 known OS fingerprints and prints out details about the OS
* -o (Not 0, the letter) calls the OS test
* --osscan-limit 
  * At least one open and one closed TCP port that are known will make it more effective
* --max-os-tries (Sets max number of OS detection)
  * Will try 4 more times by default if it cant detect the first time
  * May want to set a lower value
