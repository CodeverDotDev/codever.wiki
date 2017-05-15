# Production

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

## Install Nginx

Nginx is available in Ubuntu's default repositories. So to install it, execute the following in your shell:

```
sudo apt-get update
sudo apt-get install nginx
``` 
You will probably be prompted for your user's password. Enter it to confirm that you wish to complete the installation. The appropriate software will be downloaded to your server and then automatically installed.

## Verify Web Server
At the end of the installation process, Ubuntu 16.04 starts Nginx. The web server should already be up and running.
We can check with the [systemd](https://en.wikipedia.org/wiki/Systemd) init system to make sure the service is running by typing:

```
$ systemctl status nginx
```


Now go in the browser type in your server's domain name (in my case bookmarks.codingpedia.org) or the public IP address that corresponds to this domain. 

Now you should see the default Nginx landing page, which should look something like this:
![Welcome to nginx!](link to nginx page)

## Manage the Nginx Process


# Local machine

Before you set up the Nginx Server in production, I suggest you also install it on your local machine and test it there. See the  [official installation guide](https://www.nginx.com/resources/wiki/start/topics/tutorials/install/)for the various environments. 

I used [Homebrew](https://brew.sh/) for macOS - 
```brew install nginx```

Start the server
```
$ sudo nginx
```

Go to [http://localhost:8080](http://localhost:8080) - default port is **8080**, which can be changed to 80 by editing the file vim /usr/local/etc/nginx/nginx.conf

```
$ vim /usr/local/etc/nginx/nginx.conf
```

Now go to [http://localhost](http://localhost) and you should see the same 

As a developer is very practical to have consistency, so I configure locally the same alias as in production

```
TODO - copy aliases here 
alias nginx-start='sudo nginx'
alias nginx-stop='sudo nginx -s stop'
alias nginx-status='sudo ps aux | grep nginx'
``` 
