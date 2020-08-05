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
## Configurations for CentOS shipping to Splunk
* Download Zeek\
`cd /etc/yum.repos.d/`\
`wget https://download.opensuse.org/repositories/security:zeek/CentOS_8/security:zeek.repo`\
`yum install zeek`
* Locate the **node.cfg** file, use the following configuration as an example of what to do:\
`#Below is an example of a clustered configuration. If you use this, remove the [zeek] node above.`\
`[logger]`\
`type=logger`\
`host=hostname`\
`#`\
`[manager]`\
`type=manager`\
`host=hostname`\
`#`\
`[proxy-1]`\
`type=proxy`\
`host=hostname`\
`#`\
`[worker-1]`\
`type=worker`\
`host=hostname`\
`interface=eth0`\
`#`\
`[worker-2]`\
`type=logger`\
`host=hostname`\
`interface=ens192`

* Open **networks.cfg** have have a similar entry for your environment \
`#List of local networks in CIDR notation, optionally followed by a descriptive tag`\
`#For example, "10.0.0.0/8" or "fe80::/64 are valid prefixes`\
`172.16.19.0/29        HOST-SEGMENT`\
`10.1.110.0/24         HOST-SEGMENT`
* In **local.zeek** located in /otp/zeek/share/zeek/site/local.zeek we need to adjust the file to ship logs in JSON format. Add the following to a line about JSON or at the bottom\
`@load policy/tuning/json-logs`
* In opt/zeek/etc/zeekctl configure the retention policy if necessary in the **LogRotationInterval* line
* Add /opt/zeek/bin to your PATH variable 
* Type `zeekctl` and enter the ZeekControl menu 
* Once in the menu, enter deploy and then once started, check the status using status
* Open port 997 in the firewall permanently 
* Go to your Splunk instance on your Windows host, _Settings_ -> _Forwarding and Receiving_ and then under _Receiving Data_ click _Add New_ and add a TCP receiver on port 997 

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
