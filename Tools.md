## Passive Reconnaissance
### The Harvester
Gathers public emails, subdomains, hosts, employee names, open ports, and information from search engines, PGP key servers, and the [SHODAN](https://www.shodan.io/) database.\
Standard syntax is as follows:\
theHarvester -d [domain name] -l [number of displayed results] -b [data source like bing, google, linkedin]\
Other flags to know:\
-s - Start at certain result number (Default is 0)\
-v - Verify host name via DNS Resolution and search for virtual hosts\
-f - Save results to an HTML, XML, or both\
-n - Perform a DNS reverse query on all discovered ranges\
-c - Perform a DNA brute force for the domain name\
-t - Perform a DNS TLD expansion discovery\
-e - Use this DNS server\
-p - Port scan and check for takeovers\
-l - Limit number of results/amount of results displayed\ 
-h - Use SHODAN database\
Note: Kali 2019.4 will not run The Harvester if the command is typed as "theharvester" or "Theharvester", it only runs if you type it as "theHarvester" 
### DNSrecon
Performs recon on DNS records by checking for information on DNS servers, IP ranges, configured zones\
Standrd syntax is as follows:\
dnsrecon -d [domain] -t [search type] --xml or --html [results file]\
Other important flags to know are:\
-z - Zonewalk\
-v - Verbose lookup
### Netcraft
Located [here](https://sitereport.netcraft.com/), this is a powerful data mining tool that extracts public metadata from sites. Complete reports about a site's configurations, network set-up, domain, content management, technologies running, etc. is produced. 
### Metagoofil
Metagoofil extracts public metadata from documents through a Google search. It is also able to download to any directory or file the results.This tool also wil wait 30 seconds between each search.\
Standard syntax is as follows:\
metagoofil -d [domain name] -t [file types to download - pdf, doc,docx,ppt,pptx,xml are all common] -l [Limit on search results] -n [File download limit] -o [Specified directory that exists or is created to save files to] -f [File to save results to]
## Active Reconnaissance 
### NMAP
Used for host and service discovery on a network or host. NMAP sends packets to networks or hosts and analyzes responses to determine:
  * Active hosts on a network
  * Listening ports
  * What service is being ran on each port
  * Operating systems
  * User credentials\
Standard syntax is as follows:\
_nmap -[scan options] [IP address,domain,or range]_\
Refer to [The Active Recon notes on NMAP](https://github.com/caitlinmallen/TechWiki/wiki/Active-Reconnaissance#nmap) for more information on syntax

## Vulnerability Assessment 
### NMAP Scripts
Scripts written in Lua that support additional probing using the NSE - NMAP Scripting Engine 
* .nse files
* Kali comes with over 500 NMAP Scripts pre-installed
* Different categories 
  * Network Discovery 
  * Version Detection 
  * Vulnerability Discovery 
  * Backdoor Discovery
* Script syntax is as follows: 
nmap --script[scan, ex. script=http-malware-host or script aftp,path-vuln] target
### OpenVAS
Open Vulnerability Assessment System is a framework for several services and tools that do scanning and vulnerability management. 
* Utilizes 47,000+ Network Vulnerability Test (NVTs)
  * Written in NASL (Nesssus Attack Scripting Language)
  * Regularly written for new vulnerabilities 
* Set-up: 
  * Host-Only VM 
  * CLI: openvas-start
  * Confirm it is running with netstat -nltp to see openvasd, openvasmd, and gsad are running 
  * Open Iceweasel and connect to 127.0.0.1/gsad_port
  * Login with admin and password from the file on VM desktop
* Using OpenVAS
  * Configuration -> Targets 
    * Create target entries 
      * Name, Manual, IP, and select useful ports 
  * Configuration -> Scan Configs 
    * Review 
  * Tasks -> Add New Task 
   * Name, targets, scan config, save and run 
## Exploitation 
### CeWL
The Custom Word List Generator (CeWL) creates custom wordlists by crawling and collecting unique words. This is an easy to use app that can help pull potential passwords from bios, contact info, etc.\
By default, it sticks to the targeted site and will go 2 links in but this behavior can be changed.\
**Syntax:** cewl [OPTIONS] <url\
Some options:\
* -m, --min_word_length: Minimum word length, default is 3 
* -w,-write: Write the output to a file 
* --with-numbers: Use words with numbers as well 
* -e, --email: Use email addresses as well 
### Rsmangler
Used with a wordlist, this "mangles" the wordlist to manipulate it in ways similar to John the Ripper. The difference is that it will take the input words and  generate all permutations and acronyms of the words in the order they appear before doing other mangling.\
**Syntax:** rsmangler --file wordlist.txt 
Some options:\ 
* -f, --file: Input the file to mangle 
* -o, --output: The file to output to 
* -x, --max: Max word length 
* -m, -min: Minimum word length 
* -- leet, -t: Leet speak 
* --years, -y: Add all years from 1990 to present at the start and end 
### Hydra
Hydra is a login cracker that supports numerous protocols to attack.\
**Syntax:** hydra  hydra [-l LOGIN|-L FILE] [-p PASS|-P FILE]] | [-C FILE]] [-e nsr] [-o FILE] [-t TASKS] [-M FILE [-T TASKS]] [-w TIME] [-W TIME] [-f] [-s PORT] [-x MIN:MAX:CHARSET] [-SuvV46] [service://server[:PORT][/OPT]
### Medusa
A brute forcer\
**Syntax:** [-h host|-H file] [-u username|-U file] [-p password|-P file]
Some options: 
* -H: File with target hostnames or IPs 
* -p: Password to test
* -U: Username list file to test
### Ncrack
A cracking tool\
**Syntax:** ncrack [OPTIONS] [TARGET SPECIFICATIONS]
Some options: 
* -U: Username list file
* -P: Password list file 
### Metasploit
Used to exploit remote machines for the sake of penetration testing or demos of vulnerabilities. Delivers a payload to a machine to exploit a vulnerability and gain access. \ 
**How to use** 
* Execute: `msfconsole` in the Kali terminal to bring up the Metasploit console 
* Run a a port scan against your target or target network in Metasploit with `nmap [OPTIONS] [TARGET]`
* Search for vulnerabilities to use based off open ports and services. Use `searc [KEYWORD]` to find modules 
* Once you find a module, `use [ENTIRE PATH OF THE MODULE]`
* Use `show options` to show what you can set with `set [OPTION] [WHAT TO SET AS]`
* Can also deliver different payloads 
* Once ready, `exploit` and see what happens 
### John the Ripper
You will need a copy of a password hash file to use John, John is able to "unshadow" passwords.\
**Syntax:** ./john.exe [PASSWORD FILE] and ./john.exe --show passwordfile 
### BeEF
Short for the Browser Exploitation Framework. This is a web app penetration testing tool that is able to test client-side attack vectors.\
BeEF hooks onto one or multiple web browsers for the application to launch directed command modules. Each browser has different security contexts and may provide different unique attack vectors.\
How to use:\
* apt install beef-xss
* Once launched, you need to hook a web browser. 
