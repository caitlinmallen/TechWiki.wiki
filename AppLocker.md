# AppLocker
### Intro 
* Introduced in Windows 7 and Server 2008 R2 
* Allows for whitelisting and blacklisting applications users and groups can run based on unique file identities 
  * Using AppLocker rules 
* Mitigate against unknown applications in environment 
* Helps achieve security and compliance requirements
* Enhances security by providing an additional layer of defense-in-depth strategy 

### Whitelisting and Blacklisting 
* Allows for a limited number of programs to run, any other programs are blocked

### What can this mitigate?
* Malicious email with malicious attachment that will execute macros when opened 
* Websites downloading programs to your device and executing them 
* Running applications from removable media 
* Installing an app without an admin knowing 

### Rule Types 
* File hashes 
* Path 
* Publisher

### Limitations 
* Does not protect against files already opened in memory for non-execute
* Not suitable for businesses where app installation is not centralized and goes through approval process