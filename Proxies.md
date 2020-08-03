# Proxies 
### What is it?
* Server that acts as an intermediary for requests from clients seek resources 
* Client connects to proxy server, requests information, and the proxy server evaluates the request to simplify and control complexity 

### Types
* Network-based
  * Forward Proxy 
  * Reverse Proxy 
* Application-based 
  * TOR
  * BurpSuite 
  * Anonymization tools

### Forward Proxy
* Handles outgoing requests from internal devices accessing Internet 
* Masks and handles web requests on device's behalf 
* What most people are talking about when referring to a proxy, usually letting devices behind a firewall access the Internet
* Can help bypass network block without alerting the firewall by using a proxy 
* Client anonymity 
### Reverse Proxy 
* Sits in front of web servers and forwards client requests to those servers
* Implemented for security, performance, and reliability 
* Can do authentication, cache, or decrypt data 
* Reverse proxies do not load balance, they are gateways to a server or group of servers
  * Provide back-end anonymity 
### Load Balancing 
* Distribute traffic load 
  * Round robin 
  * Least connections 
  * Least bandwidth 
  * Connection source 
* Server pool all handles requests for the same site 

### Security & Logging 
* Filter unwanted traffic 
  * Domains 
  * Files 
  * User 
  * Durations
* Can log everything for reports, troubleshooting, investigations, etc. 
### Transparent vs. Explicit 
* Transparent proxy (in-line proxy) is a server that sits between your computer and Internet and redirects requests and responses without modifying them 
  * Traffic directed into a proxy server at the network layer without any client configurations being required 
    * Ideal for situations where you can't change client behavior 
* A proxy server does that does not modify your requests and responses id defined as non-transparent
### Performance/Caching 
* Reduces bandwidth and improves response times by caching and reusing frequently-requested webpages 
  * Makes the most of Internet connection 
* Optimizes data flows between clients and servers 
  * Caches frequently-used content to save bandwidth 
* Reduce server load and improve delivery speeds to clients by copying only the content being used, rather than inefficiently copying everything