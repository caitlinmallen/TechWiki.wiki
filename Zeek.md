# Zeek
### What is Zeek?
* Used to be known as Bro 
* Passive, open-source network traffic analyzer 
* Primarily a security monitor that inspects all traffic on a link in-depth for signs of suspicious activity 
* Started in 1995 at the Lawrence Berkeley National Laboratory (LBNL) with support of DoE
### What is it used for?
* Network Security Monitoring (NSM)
* Intrusion Detection
* Network Forensics/Investigations
* Solution development 
* Research 
**Supports all different protocols! Even SMB! **
### How it works 
* By default, it sees network traffic using an application protocol it knows about 
  * Will log the details of these transactions with a .log extension 
* Gives you a mechanism to create custom logic for processing the transactions in the traffic it is examining 
* Treats the actions taken by a protocol as a series of events 
  * Can register event handlers written in the Zeek code 
### Useful configs
* $PREFIX/etc/node.cfg
  * Monitoring interface
* $PREXIFX/etc/networks.cfg
  * Configure the monitored environment 
* $PREFIX/etc/broctl.cfg
  * Configure the email address to receive messages and a desired log archival frequency 
## Configurations for CentOS
* Download Zeek
`cd /etc/yum.repos.d/`\
`wget https://download.opensuse.org/repositories/security:zeek/CentOS_8/security:zeek.repo`\
`yum install zeek`
* Locate the **node.cfg** file, use the following configuration as an example of what to do:
``

### How to deploy
**BroControl**
* Command usage 
  * broctl > Starts Bro/Zeek
* [BroContro] > install
* [BroControl] > start 
### Where is the data?
* Generated and stored logs are found under $PREFIX/logs/current
* Weird.log
  * Unusual or exceptional activity that indicates malformed connections or traffic that doesn’t conform to a particular protocol
* Notice.log 
  * Identifies specific activity that Bro identifies as interesting, odd, or bad
* Conn.log
  * The core/netflow of Zeek’s output 
  * “Connection” logs
### Demos Using Zeek
* Running on the CLI 
  * Monitoring Live network traffic
    * bro -i ens32
  * Add more detection options 
    * bro -i ens32 local
* Analyzing Captures 
  * Default Analysis 
    * bro -Cr capture.pcap
  * Add more detection options 
    * bro -r capture.pcap local
  * Specify site network in the CLI 
    * bro -r capture.pcap local “Site::local_nets += { Network/CIDR }
* Calling Scripts
  * Default searching path 
  * Current working directory - ./ 
  * PREFIX/share/bro
  * PREFIX/share/policy
  * PREFIX/share/site
* Custom script 
  * bro -r capture.pcap script.bro 
* Directory of scripts using prefix path 
  * bro -r capture.pcap protocols/ssl/validate-certs 
* Bro-cut 
  * Useful for parsing logs from Zeek
  * Just specify what you want and can use for report generating
### Other Considerations
* Netflow still matters
* Can’t deploy a sensor 
* Zeek logs are bidirectional and don’t get written until the session is over 
* Not interested in history and service that make Zeek sessions different 
### Centralize and Organize Data  
* Centralized 
  * Make it accessible from one location 
  * SIEMs, File servers, etc. 
* Organized
  * Label related groups (systems, sites)
  * Keep track of systems of interest
  * Becomes critical as scale increases
### Integration
**ELK**
* [ELK Bro Guide](https://logz.io/blog/bro-elk-part-1/)\
**Splunk**
* [Splunk Add-on for Zeek](https://splunkbase.splunk.com/app/1617/)
* [SplunkDocs on Zeek](https://docs.splunk.com/Documentation/AddOns/released/BroIDS/Description)
