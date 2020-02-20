# Packet Tracer
## Troubleshooting Methods
### Simulation Mode
* Realtime does not let you easily find where things are failing, traceroute can help, but is not easy to visualize
* Helps with visualizing where failure is happening for immediate remediation
1. In the bottom right corner, click Simulation Mode
2. Click on the packet icon in the top bar (Envelope with plus sign) and assign to the source and destination device
3. Click the forward buttons to watch where the packet goes
4. Eventually, if failure is occurring, you will see the packet end up at a device with an X going through it, this is where the issue is. Clicking on it shows the info on the packet
5. If no failure is present, a green check will go through the packet
6. Open filters and you can select what protocols to display if you do not need to see all of the protocols and only want, for example, ICMP from a ping