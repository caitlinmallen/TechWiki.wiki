# Network Redundancy
# Network Redundancy Lab

This lab addresses redundancy, specifically in the vyOS firewalls. In the case of one firewall going down, the other firewall is able to pick up and continue operations to prevent downtime. Using the Virtual Router Redundancy Protocol (VRRP), this creates a virtual gateway.

Virtual gateways help solve the issue of traffic not being able to leave its subnet because there is only one known default gateway. The virtual gateway is given its own IP address and it our case use VRRP. Other protocols like the Hot Standby Routing Protocol (HSRP) and Gateway Load Balancing Protocol (GLBP) exist and could also be used.

VRRP has a physical IPv6 address and a virtual address. When started up, routers will select the highest priority router to become the master which will assign the virtual address to its interface. All routers with lower priority become backups. In this lab, the host, vyos1, will be the master, and vyos2 will be the backup.

## Steps Taken to Complete Lab

### Initial Configuration

Initially, some steps need to be taken to configure the firewalls so Ansible can work. SSH was enabled system wide on both firewalls and interfaces were assigned in both vSphere and on the firewall. Ansible configured everything else which will be highlighted later.

### Setting up Web01

Using nmtui, assign the proper gateway, DNS, and IP address. I added a sudo user with the name Caitlin using the following.

``` sudo adduser caitlin

Sudo usermod -aG wheel caitlin ```

I installed HTTP and opened the firewall to allow for port 80 on the host using the following:

``` sudo yum -y update &amp;&amp; sudo yum -y install httpd

sudo firewall-cmd –add-port=80/tcp –permanent &amp;&amp; sudo firewall-cmd –reload

sudo systemctl enable httpd &amp;&amp; sudo systemctl start httpd

```

You can in the index.html file located under /var/ww/html add some lines of HTML to create a webpage, I did not but will in the future if required. The curl command will just show the Apache server information.

### Setting up MFA on CentOS 7

Google Authenticator is quick to set up on CentOS 7. A one-time code will be required each time a login is attempted through SSH. I used my iPhone&#39;s Google Authenticator app to get the one-time code.

On web01, install using the following:

``` sudo yum -y install epel-release

sudo yum -y install google-authenticator

google-authenticator 
``

You can scan the QR code or manually input the key into your Authenticator app and take a photo or note of the backup codes.

In /etc/pam.d/ssh, add the following

```
auth required pam\_unix.so try\_first\_pass

auth required path\_google\_authenticator.so 
```

Then uncomment in /etc/ssh/sshd\_config the following:

``` ChallengeRespomseAuthentication yes ``` and comment the line that says no

Add to the bottom of the configuration file the following as well:

``` Match User \&lt;centOS user\&gt;

AuthenticationMethods keyboard-interactive ```

Restart SSH and attempt to login with SSH.

### Setting up Ansible on xubuntu-wan

Ansible was installed on xubuntu-wan using the following:

``` sudo apt update -y &amp;&amp; sudo apt install -y ansible &amp;&amp; sudo apt install -y python3-pip &amp;&amp; sudo pip3 install paramiko```

Paramiko lets you run tasks with SSH and is needed.

You will need to generate SSH keys and copy them to each firewall, this can be done with ```ssh-keygen``` and then copy them over with ```ssh-copy-id ~/.ssh/id_rsa.pub user@firewall```

Test SSH to ensure it works on the hosts before moving on.

In the /etc/ansible/hosts file, append the file to look similar to point Ansible to the right firewalls and right user

```

[firewalls]

10.0.17.16

10.0.17.56

[firewalls:vars]

ansible\_network\_os=vyos

ansible\_user=caitlin```

### Ansible playbook

The playbook used can be found [here](https://github.com/caitlinmallen/sec440/blob/main/Network_Redundancy/Project1_playbook.yml), it will feature all commands needed to deploy the firewall. The high-availability configuration is at the bottom. The Ansible vyos\_config module site was incredibly useful and I attempted to use the vyos.vyos.vyos\_config module but had no success. It is important to make sure spacing is correct and &quot;save: yes&quot; is in the playbooks or else the changes will not persist after reboot.

To run the playbook, I used the following command.

```ansible-playbook -i hosts \&lt;playbook\&gt;.yml --verbose```

## Tools &amp; Reflections

A tool I liked using to write my firewall rules and easily transfer between my local host and Xubuntu host is Atom. This is a text-editor I have used for Splunk search queries and enjoy the ability to integrate my Github into so I can work from anywhere. This made transferring the playbook back and forth with the limited VM resources easy. I installed this on my Xubuntu host and would pull down my sec440 repo.

One of the biggest lessons I learned is how to creatively troubleshoot. My troubleshooting skills have gotten good in the past 4 years, but this lab pushed them to an extreme. I had an issue with Ansible that nobody who I asked for help could figure out. I did however find the error I had on a website written in Japanese, used Google Translate to view the webpage, and then found another Japanese article that helped clean up everything and Ansible fully ran without issue. I never got much out of the Ansible labs in the past, so to actually learn how to use it was super fun and really cool. In the time I made my playbook and troubleshot, I could have set up the firewalls manually, but it was so cool in the end to watch Ansible do everything in one minute.

Checking interfaces I always forget, I wasted so much time with networking only to realize I didn&#39;t change the Vsphere interface.

## References

[https://networklessons.com/cisco/ccie-routing-switching/vrrp-virtual-router-redundancy-protocol](https://networklessons.com/cisco/ccie-routing-switching/vrrp-virtual-router-redundancy-protocol)

[https://networklessons.com/cisco/ccie-routing-switching/introduction-gateway-redundancy/](https://networklessons.com/cisco/ccie-routing-switching/introduction-gateway-redundancy/)

[https://wiki.vyos.net/wiki/VRRP](https://wiki.vyos.net/wiki/VRRP)

[https://docs.ansible.com/ansible/latest/network/user\_guide/platform\_vyos.html](https://docs.ansible.com/ansible/latest/network/user_guide/platform_vyos.html)

[https://atom.io/](https://atom.io/)

[https://js4jirb27poasw5xttbmv72qly--tekunabe-hatenablog-jp.translate.goog/entry/2020/04/14/ansible\_vyos\_intro](https://js4jirb27poasw5xttbmv72qly--tekunabe-hatenablog-jp.translate.goog/entry/2020/04/14/ansible_vyos_intro)

[https://translate.google.com/translate?sl=auto&amp;tl=en&amp;u=https://zenn.dev/billy/articles/1ddf4835c9d660878b98](https://translate.google.com/translate?sl=auto&amp;tl=en&amp;u=https://zenn.dev/billy/articles/1ddf4835c9d660878b98)