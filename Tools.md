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
Used for host and service discovery on a network or host. NMAP sends packets to networks or hosts and analyzes responses to determine:\
  * Active hosts on a network
  * Listening ports
  * What service is being ran on each port
  * Operating systems
  * User credentials\
Standard syntax is as follows:\
_nmap -[scan options] [IP address,domain,or range]\_ 
Refer to [The Active Recon notes on NMAP](https://github.com/caitlinmallen/TechWiki/wiki/Active-Reconnaissance#nmap) for more information on syntax