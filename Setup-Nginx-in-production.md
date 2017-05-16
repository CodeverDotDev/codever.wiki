NGINX is a free, open-source, high-performance HTTP server and reverse proxy, as well as an IMAP/POP3 proxy server. It supports #codingmarks as web server to serve static files and as a reverse proxy for the NodeJS API and Keycloak Server.

The server we are setting up Nginx for, is an Ubuntu 16.04.1 LTS:
```
$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 16.04.1 LTS
Release:	16.04
Codename:	xenial
```

Nginx is available in Ubuntu's default repositories. But the version available there is a little bit out-dated (when I initially installed `sudo apt-get update; sudo apt-get install nginx` from there it was `1.10.0`). You can see [here](http://nginx.org/en/CHANGES) the Nginx changelog.

## Install Nginx latest version

To install the latest version (at the time of this writing [2017.05.15] is 1.12.0)  we will add the official Nginx repositories. At the end of the _/etc/apt/sources.list_ file we append the following stanza(=config snippet):

```
# Nginx repositories 
deb http://nginx.org/packages/ubuntu/ xenial nginx
deb-src http://nginx.org/packages/ubuntu/ xenial nginx
```

**Note** 
* **xenial** is the Ubuntu release we are using (see command above). For a mapping of Ubuntu versions to release names, please visit the [Official Ubuntu Releases page](https://wiki.ubuntu.com/Releases).
* if there is concern about persistence of repository additions (i.e. DigitalOcean Droplets), the appropriate stanza  may instead be added to a different list file under _/etc/apt/sources.list.d/_, such as _/etc/apt/sources.list.d/nginx.list_.

Ok, now we can install nginx by issuing the following commands:
```
$ sudo apt-get update
$ sudo apt-get install nginx
``` 
You will probably be prompted for your user's password. Enter it to confirm that you wish to complete the installation. The appropriate software will be downloaded to your server and then automatically installed.

## Verify Web Server
At the end of the installation process, Ubuntu 16.04 starts Nginx. The web server should already be up and running. We can check with the [systemd](https://en.wikipedia.org/wiki/Systemd) init system to make sure the service is running by typing:

```
$ systemctl status nginx
```

The output should be similar to the following:
```
● nginx.service - LSB: Stop/start nginx
   Loaded: loaded (/etc/init.d/nginx; bad; vendor preset: enabled)
   Active: active (running) since Mon 2017-05-15 09:21:58 CEST; 20min ago
     Docs: man:systemd-sysv-generator(8)
  Process: 3133 ExecStart=/etc/init.d/nginx start (code=exited, status=0/SUCCESS)
 Main PID: 24279 (code=exited, status=0/SUCCESS)
   CGroup: /system.slice/nginx.service
           ├─3141 nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx.con
           └─3142 nginx: worker process
```

Now go in the browser type in your server's domain name (in my case bookmarks.codingpedia.org) or the public IP address that corresponds to this domain. 

Now you should see the default Nginx landing page, which should look something like this:
![Welcome to nginx!](https://raw.githubusercontent.com/wiki/Codingpedia/bookmarks-api/images/welcome-nginx.png)

## Manage the Nginx Process
Now that we have our web server up and running, we can go over some basic management commands.

To stop the web server, we can type:
```
$ sudo systemctl stop nginx
```

To start the web server when it is stopped, type:
```
$ sudo systemctl start nginx
```

To stop and then restart the service again, type:
```
$ sudo systemctl restart nginx
```

By default, Nginx is configured to start automatically when the server boots. If this is not what you want, you can disable this behavior by typing:
```
$ sudo systemctl disable nginx
```

To re-enable the service to start up at boot, you can type:
```
$ sudo systemctl enable nginx
```

## Nginx Config Files and Directories
### Content
* _/var/www/html_: the actual web content, which by default only consists of the default Nginx page you saw earlier, is served out of the _/var/www/html_ directory.
 For the default's sake and due to the fact there is only one website site being served by NGINX, I deploy here the generated [front end](https://github.com/Codingpedia/bookmarks) part with Angular CLI. 
 
### Server Configuration
* _/etc/nginx_: the nginx configuration directory; all of the Nginx configuration files reside here
* _/etc/nginx/nginx.conf_: the main Nginx configuration file; this can be modified to make changes to the Nginx global configuration. 
(the location depends on the package system used to install NGINX and the operation system. 
It is typically one of _/usr/local/nginx/conf_, _/etc/nginx_, or _/usr/local/etc/nginx_)
* _/etc/nginx/sites-available_: the directory where per-site "server blocks" can be stored; 
Nginx will not use the configuration files found in this directory unless they are linked to the `sites-enabled directory (see below). `
Typically, all server block configuration is done in this directory, and then enabled by linking to the other directory.
* _/etc/nginx/sites-enabled/_: the directory where enabled per-site "server blocks" are stored. 
Typically, these are created by linking to configuration files found in the `sites-available` directory.
* _/etc/nginx/snippets_: this directory contains configuration fragments that can be included elsewhere in the Nginx configuration.
 Potentially repeatable configuration segments are good candidates for refactoring into snippets.

### Server Logs
* _/var/log/nginx/access.log_: every request to your web server is recorded in this log file unless Nginx is configured to do otherwise.
* _/var/log/nginx/error.log_: any Nginx errors will be recorded in this log.

## Codingmarks Configuration

In this section we address the details of NGINX configuration set up for #codingmarks. Before reading any further,
my advice is to read the [Understanding the Nginx Configuration File Structure and Configuration Contexts](https://www.digitalocean.com/community/tutorials/understanding-the-nginx-configuration-file-structure-and-configuration-contexts),
if you don't have a clear understanding on how NGINX config files are structured.

> Because our NGINX serves currently only one website we have a little more freedom.
 
### nginx.conf 
> Before modify anything on this file make a backup of it - `$cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup`


## Configure Nginx aliases
I am a huge aliases fan - see [A developer's guide to using aliases](http://www.codingpedia.org/ama/a-developers-guide-to-using-aliases/), so I have all the Nginx commands bundled in a Nginx section in _~/.bash_aliases_:
```
# Nginx
alias nginx-start="sudo systemctl start nginx"
alias nginx-stop="sudo systemctl stop nginx"
alias nginx-restart="sudo systemctl restart nginx"
alias nginx-status="systemctl status nginx"
alias nginx-reload="sudo kill -HUP `cat /var/run/nginx.pid`"
alias nginx-vim-default="sudo vim /etc/nginx/sites-available/default"
alias nginx-vim-nginx.conf="sudo vim /etc/nginx/nginx.conf"
alias nginx-tail-error.log="sudo tail -f -n200 /var/log/nginx/error.log"
alias nginx-tail-access.log="sudo tail -f -n200 /var/log/nginx/access.log"
alias nginx-cd-nginx.conf="cd /etc/nginx/"
alias nginx-verify-config="sudo nginx -t"
alias nginx-config-backup=nginxconfigbackup

nginxconfigbackup(){
  sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/defalult.$(date "+%Y-%m-%d_%H:%M")-$1 #the parameter ending is the comment use dashes "-" between words
}
```


##References
* https://nginx.org/en/docs/
* https://www.nginx.com/resources/admin-guide/configuration-files/
* https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-16-04