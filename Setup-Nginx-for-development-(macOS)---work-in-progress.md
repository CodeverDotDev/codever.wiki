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