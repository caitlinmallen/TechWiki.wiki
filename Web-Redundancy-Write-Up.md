# Using PCSD Red Hat High Availability Cluster 
In this lab, instead of using a proxy, I used the Red Hat PCSD High Availability cluster that allows for failover. Overall simple install and configuration, felt more simple than using a proxy and essentially allows the two web hosts to IP share. 
Below are the following configurations I did to create a cluster that shares an IP of 10.0.5.110
```On Web01 and Web02
yum install pcs pacemaker fence-agents-all -y
firewall-cmd --add-service=high-availability --permanent && firewall-cmd --reload
firewall-cmd --list-all
passwd hacluster
systemctl enable pcsd
systemctl start pcsd
pcs cluster auth 10.0.5.100 10.0.5.101
```

```On Web01
pcs cluster setup --start --force --name webserver 10.0.5.100 10.0.5.101
pcs cluster enable --all
pcs resource create VirtualIP IPaddr2 ip=10.0.5.110 cidr_netmask=24 --group webserverCA
```

```On Web01 and Web02
pcs property set stonith-enabled=false
systemctl restart pcsd
```
## Firewall
The one hiccup I had was actually with NAT, and it wasn't anything that I thought of and I actually asked Brandon Wilbur for his opinion. In NAT rule 40, I had indicated the source address of 10.0.17.76, the WAN virtual IP. Turns out, I had to completely remove the NAT source section and just add the destination address of the shared IP as seen below. 

```
rule 40 {
            action accept
            description "HTTP to webs"
            destination {
                address 10.0.5.110
                port 80
            }
```
Overall, this was the only issue I had. Pretty fun to make some cool moving text in HTML and did not have fun with NAT but was a learning experience.