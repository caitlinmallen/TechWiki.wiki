# AnyRun
### What is it? 
* Online sandbox application for malware analysis or to run suspicious executable or visit sites with system and network level activity recorded 
* Free version has a ton of great features available and there is a subscription as well 
* Ways to use 
  * Research
  * Analysis 
  * Analysis Results

### How to use
1. Set up a new task 
  1. Select the file or URL to analyze 
  2. Select the OS (Windows 7/8/10) for the sandbox 
  3. Select connectivity options to use 
  4. Select preloaded software 
  5. Select how long the session should last 
2. Click 'Run'
  1. AnyRun will build the environment and display the environment, then launch the program 
3. Interact with the desktop, click buttons, open the Start Menu, act like any computer user as your file is executed or URL visited
4. Watch network requests and processes being created in real-time 
  1. You can click on specific requests to see network specifics about the request and response 
5. Click launched processes and see what was modified, registry changes made, and libraries used 

### Research 
* Research threats using public tasks others have run 
  * Great to research specific malware and see what it can do to a computer 
  * Great to see if a URL is malicious or not from a phishing email or just searching the web 
  * Emotet, Ryuk, Trickbot, anything you want to see 
* Extremely valuable OSINT tool since submissions are made and file hashes are included 
* Use to extract IOCs and BOCs to identify threats 

### Analysis 
* Submit or upload your own URL or file for your own analysis 
* Click New Task and go through the proper steps to configure an environment and execute/visit 
* An advanced screen allows for more advanced configurations
* Watch your environment as you execute malware or visit a site and see what will happen
* Once over, you will have your results displayed and a playback 
* DO NOT RUN ANYTHING SENSITIVE, IT IS SUBMITTED FOR THE PUBLIC TO SEE
* Session timeout 
  * Default is 60 seconds, you may need to add time 
  * Malware authors will delay execution to avoid sandbox analysis 
*User Required Actions 
  * Be aware you may be required to take action in the VM 
### Analysis Results 
* Info Block 
  * Sample source, environment it was run in, detected threat tags 
  * Captured IOCs 
  * Download the sample 
  * Process graph to show parent-child relationships 
  * AAT&CK matrix shows the techniques observed 
* Process 
  * Relevant processes listed with full command line 
    * Nested parent-child processes 
  * Clicking these shows details pane 
  * More info shows advanced details 
* Network 
  * Show HTTP requests and code 
  * Connections by protocol 
  * DNS Reuqests with responses 
  * Output the alerts from Suricata IDS 
  * PCAP icon allows you to download packet capture 
* Files
  * Shows process, full path, filename, and file type of any created or modified file 
  * Has details of it when you click on these 
    * MIME Type 
    * Hash 
    * Content preview