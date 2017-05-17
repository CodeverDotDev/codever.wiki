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

 
### nginx.conf 

> Before modify anything on this file make a backup of it - `$cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup`

Here is the current file:
```
user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
        worker_connections 768;
        # multi_accept on;
}

http {

        ##
        # Basic Settings
        ##

        sendfile on;
        tcp_nopush on;
        tcp_nodelay on;
        keepalive_timeout 65;
        types_hash_max_size 2048;
        # server_tokens off;

        # server_names_hash_bucket_size 64;
        # server_name_in_redirect off;

        include /etc/nginx/mime.types;
        default_type application/octet-stream;

        ##
        # Logging Settings
        ##

        access_log /var/log/nginx/access.log;
        error_log /var/log/nginx/error.log;
        
        ##
        # Gzip Settings
        ##

        gzip on;
        gzip_disable "msie6";

        # gzip_vary on;
        # gzip_proxied any;
        # gzip_comp_level 6;
        # gzip_buffers 16 8k;
        # gzip_http_version 1.1;
        gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

        ##
        # Virtual Host Configs
        ##

        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;
}
```

Let's go through the sections, one by one.

#### Global context
We will begin with the core directives:

```
user www-data;
worker_processes auto;
pid /run/nginx.pid;

events {
        worker_connections 768;
        # multi_accept on;
}
```
* **user** - defines which Linux system user will own and run the nginx server. Most Debian-based distributions use www-data but this may be different in other distros.
* **worker_process** - defines how many threads, or simultaneous instances, of nginx to run. You can learn more about this directive and the values of adjusting it [here](http://wiki.nginx.org/CoreModule#worker_processes).
* **pid** - defines a _file_ that will store the process ID of the main process.
* **worker_connections** - sets the maximum number of simultaneous connections that can be opened by a worker process.

#### HTTP (universal configuration)

The next section of the _nginx.conf_ file covers the HTTP directives, which will hold the majority of the configuration, when we 
configure NGINX as a web server and reverse proxy, as our case.

Note:
* the `include` statement at the beginning of this section includes the file `mime.types` located at _/etc/nginx/mime.types_; this means that anything written in the _mime.types_ file
is interpreted as if it was written in the `http{}` block; this approach allows us to include a lengthy amount of information in the http { } block without having it clutter up the main configuration file.
 Try to avoid too many chained inclusions (i.e., including a file that itself includes a file, etc.). Keep it to one or two levels of inclusion if possible, for readability purposes. 
* we can always include all files in a certain directory with the directive: `include /etc/nginx/sites-enabled/*;`
* or we can include all _.conf_ files in a directory, as above `include /etc/nginx/conf.d/*.conf;;`
* the `gzip directive tells the server to use on-the-fly gzip compression to limit the amount of bandwidth used and speed up some transfers. 
For full definitions of the gzip options, check out [this page](http://nginx.org/en/docs/http/ngx_http_gzip_module.html) from the nginx docs.
For example the gzip_comp_level sets the gzip compression _level_ of a response, trades CPU for bandwidth (values from 1 to 9, defaults to 1)

> For detailed explanations of every directive in the HTTP block, check out [this page](https://www.linode.com/docs/web-servers/nginx/how-to-configure-nginx) from the nginx documentation.

### Server (Virtual Domains Configuration)

The HTTP block of the _nginx.conf_ file contains the statement include _/etc/nginx/sites-enabled/*;_.
 This allows for server block configurations to be loaded in from separate files found in the sites-enabled sub-directory.
  Usually these are symlinks to files stored in _/etc/nginx/sites-available/_. By using symlinks we can quickly enable or disable a virtual server while preserving its configuration file.
   Nginx provides a single default virtual host file, which can be used as a template to create virtual host files for other domains:

```
$ sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/bookmarks.codingpedia.org
```


In the end we need to activate the host by creating a symbolic link between the sites-available directory and the sites-enabled directory:
```
$ sudo ln -s /etc/nginx/sites-available/bookmarks.codingpedia.org /etc/nginx/sites-enabled/bookmarks.codingpedia.org
```

To both avoid the "conflicting server name error" and ensure that going to your site displays the correct information,
 we disable the "default" server block by removing the symbolic link to it:
```
$ sudo rm /etc/nginx/sites-enabled/default
```

> One last thought: checkout the [Nginx Pittfals](http://wiki.nginx.org/Pitfalls) wiki page to avoid doing the BAD things... 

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


## References
* https://nginx.org/en/docs/
* https://www.nginx.com/resources/admin-guide/configuration-files/
* http://nginx.org/en/docs/ngx_core_module.html
* http://nginx.org/en/docs/http/ngx_http_core_module.html
* https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-16-04
* https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04
* https://www.linode.com/docs/web-servers/nginx/how-to-configure-nginx
* https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-virtual-hosts-server-blocks-on-ubuntu-12-04-lts--3