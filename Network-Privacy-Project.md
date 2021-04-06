# Remote Desktop Gateway

In this configuration, it is assumed a domain has been set up and RD Session Host and RD License Server roles have already been installed (they can be installed during RG Gateway installation if needed). Two Windows hosts are needed, one with Server Manager.

1. In Server Manager, in Add roles &amp; Features go to role-based installation and select your server.
2. In Server roles, expand Remote Desktop Services and select Remote Desktop Gateway (and RD Session Host and License Server if needed). Everything else can be kept as the defaults.
3. Reboot the server after this.
4. In Server Manager, go to Remote Desktop Services, Servers, and under your server&#39;s name, right click and select RD Gateway Manager.
5. In RD Gateway Manager, expand the tree and go to policies. Create a &quot;Connection Authorization Policy&quot; (\CAP) so users can login to the gateway and &quot;Resource Authorization Policy&quot; (RAP) for the resources to be accessed.
6. An SSL certificate will need to be created to allow for the client to connect to the server. A self-signed certificate will need to be created by going to RD Gateway Manager and then Properties. Under Properties, click the SSL Tab and then create a self-signed cert. Click on &quot;create and import certificate&quot;, change the certificate name to the public IP address. Export the certificate and send to the client.
7. On the client, you will need to add the certificate to your trusted certificates by double clicking on the certificate and clicking &quot;Install Certificate&quot; or in certlm, manually adding it under the Trusted Root Certificate Authories.
8. RD Gateway Manager statuses should be showing as green to show they are properly working
9. In Services, change the RD Gateway Service (named TSGateway) to startup type &quot;Automatic&quot; instead of &quot;Automatic (Delayed Start)&quot;.
10. On the client, open the Remote Desktop Client and fill in the computer name and user with the domain.
11. In the advanced tab, click settings and then select &quot;use these gateway settings&quot;, enter the IP address of the server and uncheck &quot;Bypass RD gateway server for local addresses&quot;.
12. On the server, you can also turn off four inbound Windows firewall rules for Remote Desktop port 3389 FOR PUBLIC PROFILE (Remote Desktop – User Mode (TCP-In) and (UDP-In) and Remote Desktop Services – User Mode (TCP-In) and (UDP-In). Click the firewall rule, go to the advanced tab, uncheck the &quot;Public&quot; box and RDP traffic should go over port 443 outside the server and then 3389 inside the server.
13. On the client, click OK and then connect. You will need to provide credentials before the RDP session is successful.
![](https://github.com/caitlinmallen/sec440/blob/main/Network_Privacy/networkpriv.png)