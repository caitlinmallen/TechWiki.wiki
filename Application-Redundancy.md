DokuWiki is an open-source wiki software that does not use databases, instead it uses plain files. This was chosen due to the ease of installing it ontop of the Apache web server as well as my past experience using DokuWiki.

## Installing PHP

To install DokuWiki on CentOS 7, you will need to on both hosts install PHP. However, PHP 5.5 does not work with DokuWiki, so you&#39;ll want to make sure you download PHP 7.2 or higher.

Update your Linux server and Enable EPEL using the following:

`yum update`

`yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`

Enable the Remo repository for PHP 7.2

`yum install [http://rpms.remirepo.net/enterprise/remi-release-7.rpm](http://rpms.remirepo.net/enterprise/remi-release-7.rpm)`

`yum-config-manager --enable remi-php72`

Once complete, we can download PHP 7.2

To install PHP 7.2, run the following command

`yum install php72 php72-php-fpm php72-php-mysqlnd php72-php-opcache php72-php-xml php72-php-xmlrpc php72-php-gd php72-php-mbstring php72-php-json`

When done, check the version to ensure it is PHP 7.2

`php72 -v`

Create a symbolic link to /usr/bin/php

`ln -s /usr/bin/php72 /usr/bin/php`

Then verify again

`php -v`

## Installing DokuWiki

In this case, an Apache webserver was already installed on this server and these instructions assume the same.

Install DokuWiki by getting the most recent download from their website

`wget [https://download.dokuwiki.org/src/dokuwiki/dokuwiki-stable.tgz](https://download.dokuwiki.org/src/dokuwiki/dokuwiki-stable.tgz)`

`sudo tar zxvf dokuwiki.tgz -C /var/www/html/ --strip-components=1`

Secure DokuWiki using .htaccess

`cd /var/www/html`

`sudo cp .htaccess.dist .htaccess`

Configure httpd.conf so Apache restricts access to /var/www/html using .htaccess with the following modifications

`sudo vim /etc/httpd/conf/httpd.conf`

`<Directory>`

`AllowOverride none`

`Require all denied`

`<\Directory>`

`DocumentRoot "/var/www/html"`

`<Directory "/var/www"`

`AllowOverride None`

`Require all granted`

`<\Directory>`

`# Further restrict access to the default document root:`

`<Directory "/var/www/html">`

`Options Indexes FollowSymLinks MultiViews`

`AllowOverride all`

`Order allow,deny`

`allow from all`

`<\Directory>`

So DokuWiki can be used, set permissions using the following commands

`sudo chown -R caitlin:caitlin /var/www/html`

`chmod -R 777 data/ ; chmod -R 777 lib/ ; chmod -R 777 conf/`

SELinux now needs to be configured

`sudo yum -y install policycoreutils-python`

`sudo chcon -Rv --type=httpd\_sys\_rw\_content\_t /var/www/html/conf/`

`sudo chcon -Rv --type=httpd\_sys\_rw\_content\_t /var/www/html/data/`

`sudo semanage fcontext -a -t httpd\_sys\_rw\_content\_t /var/www/html/data/`

`sudo semanage fcontext -a -t httpd\_sys\_rw\_content\_t /var/www/html/conf`

`sudo restorecon -v /var/www/html/conf/`

`sudo restorecon -v /var/www/html/data/`

`sudo setsebool -P httpd\_can\_network\_connect on`

Start the httpd daemon

`sudo systemctl start httpd &amp;&amp; sudo systemctl enable httpd`

Then open the browser and go to the following to configure DokuWiki

`http://dokuwiki-server-hostname/install.php`

## Rsync

Rsync is built into Linux and stands for &quot;remote sync&quot;, this allows for remote and local file synchronization. Since DokuWiki does not use a database, this is a perfect solution that could potentially be automated as a cron job.

To sync, I ran the following

`sudo rsync -avP /var/www/html/\* /var/www/html/`

After this, restart httpd and both web servers should now have matching files and should be the same no matter which server is off.

## References

[https://www.rosehosting.com/blog/how-to-install-php-7-2-on-centos-7/](https://www.rosehosting.com/blog/how-to-install-php-7-2-on-centos-7/)

[https://computingforgeeks.com/install-dokuwiki-on-centos-7/](https://computingforgeeks.com/install-dokuwiki-on-centos-7/)

[https://forum.dokuwiki.org/d/9893-the-datadir-pages-at-data-pages-is-not-found/3](https://forum.dokuwiki.org/d/9893-the-datadir-pages-at-data-pages-is-not-found/3)

[https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories)