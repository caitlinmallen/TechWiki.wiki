# Splunk Training Course
Notes taken from the free Splunk training course offered by Splunk. 
## Module 1 - Introduction
What is Splunk?
  * Aggregate, analyze, and get answers from machines
    * Indexes any data from any source
    * Machine data flows from the devices we interact with 
    * 90% of data accumulated by organizations is machine data 
      * Some is structured, some is not 
      * Unpredictable and difficult to process\
  Useful for:
    * Application management
    * Operations management
    * Security & Compliance

## Module 2 - Splunk Main Functions
Splunk has five main functions we will investigate:\
**Indexing**\
**Searching & Investigating**\
**Adding Knowledge**\
**Monitoring & Alerting**\
**Reporting & Analyzing**\
_Indexing_\
The heart of Splunk, collecting from any datasource.
* Think of Splunk like a factory 
  * Data is the raw materials and inspectors work to label the data with a source type
  * Workers use the labels to give names to an event with timestamps
  * Events are stored in the index and they can be searched and analyzed\
_Searching & Investigating_\
Using the Splunk searchbar, you can find events containing values
*  Can search across multiple datasources
* Analyze and run statistics\
_Adding Knowledge_
  * These affect how data is interpreted and will help with reports, normalizing, and enriching data\
_Monitor & Alert_
* Identify issues, problems, and attacks before impacts
* Create alerts for specific conditions and automate a response\
_Report & Analyze_
* Create dashboards to analyze data how you want
* Kibana in the ELK Stack is exactly like this!\
\
In Splunk, there are 3 main processing components:
  * Indexer
    * Processes incoming machine data & search requests
    * Store results as events
    * Creates a number of files in sets of directories by age
      * Efficient searching
  * Search Head
    * Search indexed data (sends search strings)
    * Handle search requests and distribute the search requests to indexers
    * Consolidate and enrich results from indexers
    * Dashboards, reports, and visualizations 
  * Forwarder
    * Instances that consume data and forward to indexers for processing
    * Little resources and performance
      * Reside on machines where data is sourced from
    * Primary data supplier to indexer
  * Deploying and Scaling
    * Single instance to full infrastructure distribution
      * Single instance
        * Handles all functions:
          * Input
          * Parsing
          * Indexing
          * Searching
        * Perfect for:
          * Proof of concept
          * Personal use
          * Learning
          * Small department sized environments
      * As it scales, it is split across instances to increase capacity and indexing 
        * Clustering of search heads and indexers for making sure it is always available
## Module 3
Installing Splunk on various operating systems
  * Linux 
    * Grab software from Splunk.com with an account 
    * From Splunk Platform Products -> Splunk Enterprise -> Click the Linux tab -> Select package format for whichever distribution you are running  
    * Useful tools -> wget link if needed for CLI (obviously don’t install as root) and can live in any directory 
      * /Opt install -> tar xvzf splunk.tgz -C /opt
      * Navigate to the Splunk /bin -> cd /opt/splunk/bin
    * Most common Splunk commands
      * ./splunk start - Run Splunk
        * ./splunk start --accept-license to accept the displayed license
          * Asks you to create an admin for that instance and it will grab ports and generate keys 
            * Displays address to navigate to 
              * ./splunk stop
              * ./splunk restart
              * ./splunk help
  * Windows
    * Option for GUI installer or CLI installer
      * Will be using GUI
    * Grab from Splunk.com from Platform Products and grab Enterprise
      * Option for 32 or 64-bit 
    * Wget option does exist for CLI as well
    * Start the installer and accept license agreement (can be viewed as well) 
      * Can customize or install defaults
      * Can change installation location
      * Can choose account type 
        * Local - can access all data on or forwarded to the local host 
        * Domain - Collect from local and remote machines 
      * Create account & create shortcut options
      * Splunk should open in default browser
  * Mac OS X
    * Go to Splunk.com and grab from Platform Products 
      * Dmg is a disk image file & easy
      * Tgz is an archive of the directory to install wherever you want for production 
      * Wget is also an option
    * Click on the dmg and open the install window 
    * Go through installer 
    * Create a user in the dialogue pop up 
    * Confirmation appears if successful 
    * Terminal window is open when starting and will be asked to accept web connections, a helper link also appears (and can be started or stopped in the CLI)
      * Same common commands as Linux 
    * Splunk opens in the web browser if successful
  * Splunk Cloud
    * Subscription service and addresses need of capacity 
    * Cloud trial is only 15 days and will not last as long as the course 
    * Creates an instance once trial is activated and authentication begins when you go to access the server, once complete Splunk will open
  * Splunk Apps and Roles
    * After logging in, you are directed to an app 
      * Pre-configured environments that sit on top of the Splunk instance to extend the prebuilt knowledge and capabilities 
        * A workspace to solve specific use cases 
      * Defined by those with Admin roles 
  * 3 Main roles
    * Admin
        * Most powerful, can install apps, ingest data, and create knowledge objects
    * Power 
      * Create and share knowledge objects for user or an app and do real time searches
    * User
      * Only see their own knowledge objects and ones shared with them
    * 2 apps
      * Home app
        * Gives you a place to explore
          * Launch and manage apps, find documentation, and create dashboards
          * Admins can add and manage apps here
      * Search and reporting app
        * Most work is done here in power user role 
      * Many more apps exist and can be built 
## Module 4
* Types of Input 
  * Data needs to get into the index before it can be searched 
    * Data is added by the admin user for the deployment
* How is data ingested?
  * Many different ways and options 
  * Click Add Data icon to get to Add Data menu or through the Settings drop down in the Splunk bar 
    * Top of the page has onboarding guides for getting data 
  * 3 ways to ingest data at bottom of page
    * Upload - Upload local files that only get indexed once (good for data that won’t be updated)
    * Monitor - Monitor files & directories, HTTP Events, network ports, or from data gathering scripts
      * Windows specific data options on Windows machines 
        * Event Logs
        * File System Changes
        * Active Directory 
        * Network Information 
      * Forward - Receive data from external forwarders  
        * Most production environments use them as their main source of data input
* Upload the Data Input
  * Click on the upload data and select a file or drag and drop for indexer 
  * Splunk uses source types to categorize what is being indexed
    * Indexing process frequently references the source type and is frequently used in searching
  * If Splunk recognizes the source type, it will use a pre-assigned label 

