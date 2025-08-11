# Setting up on VPS

## Notes
This is a revision of this guide https://gist.github.com/AkihideTsugane/da91e2c99a6042a9a4b073525c064fb0 There is a few things that is wrong/not explained. But full credit goes to Akihide Tsugane for making this guide.

## Keywords
VPS - Virutal Private Server


## Requirements:
- Linux Machine with at least 1GB RAM, open ports 80 and 443. AWS EC2 Free tier machine is enough for example. This guide is based on Ubuntu 22.04, expect slight command changes with another OS/version.

- Either 1 domain name with an additional type A record or 2 domains (1 for client, 1 for server). I used dynv6.net's free service for this, freemyip.com should be working too. Any other DynDNS should be fine regardless.

- From now on,

    - Commands and file contents are in markdown.
    - The parts that have to be replaced within commands/files are [enclosed in square brackets]
    - Comments and explanations are marked in plain text.
    - [CLIENTDOMAIN] refers to the domain you chose for your client (e.g showdown.dynv6.net)
    - [SERVERDOMAIN] refers to the domain you chose for your server (e.g api.showdown.dynv6.net)

## 1 - If your machine has 1GB RAM: Make a swapfile
It is not useful for more powerful machines, but you could run out of memory while building the server without it if you’re on low spec.

First, we will update the system and the installed packages.
```bash
sudo apt update && sudo apt upgrade -y
```
Reboot your machine if needed.

Now we will create the swapfile. This is a system file that uses some of the hard drive space to help the system when it runs low on memory. If you have a low spec system, you could otherwise run into a OutOfMemoryError when building the server.

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## 2 - Install Nginx and PHP
Necessary for the server to be visible from the internet.

PHP is a scripting language suited for web development and your PS! client is a website. Nginx is a web serving software that has reverse proxy capabilities, and we will need that later on.

#### Note - Koreanpanda:
php8.1-fpm is not exactly needed, but it does provided a nice benefit of allowing you to use php scripts that is in the showdown project as well allow you to take advantage of fast-cgi which helps improve load times with showdown.

```bash
sudo apt install nginx -y
sudo apt install php8.1-fpm -y
```

### In case you are having troubles installing php8.1-fpm
There has been known problems when trying to install php8.1-fpm on newer ubuntu versions, such as 20.0+.

We need to first make sure our package manager is up to date.
```bash
sudo apt update && sudo apt upgrade -y
```
this will update the repositories for the package manager and also check to see if their is an update for the package manager and update it.

Next we need to add a repository that has php8.1-fpm in it.
```bash
sudo apt install software-properties-common ca-certificates lsb-release apt-transport-https -y
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
```

This will install the required packages we need in order to ensure that we can install php8.1-fpm.

Now we can install the package.
```bash
sudo apt install php8.1-fpm
```
## 3 - Import your files and setup their permissions
**You want both the server and the client on your machine, so you need to fork both from PS! official repositories.**

First, we will create a user ‘showdown’ that will be running the processes, which is much safer than using a privileged user. Note the password you will use, as you will need it later on.

```bash
sudo useradd -m showdown -s /bin/bash
sudo passwd showdown
```

Now, you need to import your github forks of PS! and PS!client, replacing [yourgit] of course with your own link.

```bash
cd /var/www/
sudo git clone https://github.com/[yourgit]/pokemon-showdown-client
sudo git clone https://github.com/[yourgit]/pokemon-showdown
```

### Note - Koreanpanda:
It is highly recommended to keep the repo's name to be pokemon-showdown for the server and pokemon-showdown-client for the client side. It will lower the chances of things breaking on you.

**Note** : both are downloaded into /var/www/ to make it easier to understand, but pokemon-showdown should, for best practices, be in /var/lib/ instead. If you want to do it right, just adapt this guide with that location instead. It will work either way.

Give the showdown user the rights over these folders recursively.

```bash
sudo chown -R showdown /var/www/pokemon-showdown-client
sudo chown -R showdown /var/www/pokemon-showdown
```

## 4 - Temporary configuration for Nginx
**We will change it later on when configuring SSL but for now, you need a valid config ::80 for certbot.**

```bash
sudo nano /etc/nginx/sites-available/pokemon-showdown-client
```
Delete everything then paste the text below, replace [CLIENTDOMAIN] and [SERVERDOMAIN] with your client and server domains.

```bash
server {
    listen 80;
    server_name [CLIENTDOMAIN];

    location / {
        root /var/www/pokemon-showdown-client/play.pokemonshowdown.com;
        index testclient.html;

        try_files $uri $uri/ =404;
    }
}

server {
    listen 80;
    server_name [SERVERDOMAIN];

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Create a symlink for this file in sites-enabled/. You should always edit the config file in sites-available/, the symlink will make sure your changes are reflected in sites-enabled/. Remove the default symlink and reload nginx so that the system notices your new configuration.

```bash
sudo ln -s /etc/nginx/sites-available/pokemon-showdown-client /etc/nginx/sites-enabled/
sudo unlink /etc/nginx/sites-enabled/default
sudo systemctl reload nginx
```

## 5 - Edit client and server config files, and build both.
**Some files have to be updated for client and server to work together, and avoid some common issues.**

First, we need NodeJS 14+ to build pokemon-showdown. NodeJS is a JavaScript runtime designed to build applications, such as PS!. An issue is that, as of February 2024, Ubuntu packages repositories only provide NodeJS v12.22. So we will use Nodesource to get the latest stable version instead.

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash - &&sudo apt-get install -y nodejs
```

Now, we will edit PS! configuration files to avoid some common issues.

```bash
cd pokemon-showdown/
sudo nano config/config-example.js
```

Change exports.repl from true to false, ~~exports.nofswriting doesn’t exist so you have to add it manually.~~
### Note - Koreanpanda:
exports.nofswriting is something that needs to be explained. the properity nofswriting stands for "No File System Writing", in basic terms this properity prevents the program from writing to any files, this in returns prevents changes being made from the server to your files like promoting a user, or who has what custom avatar. It can also prevent laddering systems from working correctly. I would only recommend using nofswriting if you do not plan on using anything that requires changes to be made, or your system is very poor and you need the storage.
``` js
exports.repl = false ;
// exports.nofswriting = true ; // Do not add this in unless you want to have this activated.
```

Change the exports.proxyip option to point at localhost.

```js
exports.proxyip = ["127.0.0.1"];
```

Build the server, it might take a few minutes.

```bash
sudo -u showdown node build
```

Now, we will edit some files on the client side.

```bash
cd ../pokemon-showdown-client/
sudo nano config/config-example.js
```

Change the configuration so that the client will communicate with your own server, instead of the default psim.us, over port 443.

```js
Config.defaultserver = {
        id: 'showdown',
        host: '[SERVERDOMAIN]',
        port: 443,
        httpport: 80,
        altport: 80,
        registered: true
};
```

Edit the build-indexes file, this way, the client will pull data from your server when you build it. If you don't, the client will never show the changes you made to your server (pokemon, moves, BST, etc.)

```bash
sudo nano build-tools/build-indexes 
```

Replace line 12 with the text below, replacing [yourgit] with your own link.

```js
child_process.execSync('git clone https://github.com/[yourgit]/pokemon-showdown.git', { 
```

Edit the testclient file to make it use your own config.js file.
```bash
sudo nano play.pokemonshowdown.com/testclient.html
```
Replace line 15 with the text below.
```html
<script src="config/config.js"></script>
```
Build the client. It might take a few minutes, do not panic.
```bash
sudo -u showdown node build full
```

## 6 - Configure SSL
**We will use Certbot to obtain SSL certificates and change nginx config to make it work with PS!. SSL is a security protocol that provides privacy, authentication, and integrity to Internet communications. Running a website over HTTP is depreciated, most browsers simply won't allow it anyway, but it's also unacceptable for safety reasons. We use SSL certificates to have the website running over HTTPS instead.**

First, install certbot and make it a command.

```bash
sudo snap install core; sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

Use Certbot to get valid SSL certificates for your server and client. Change [CLIENTDOMAIN] and [SERVERDOMAIN] in the command below. It will sometimes fail. If it happens, wait a bit, reload and restart nginx, and try again.

```bash
sudo certbot --nginx -d [CLIENTDOMAIN] -d [SERVERDOMAIN]
```

Give an email, agree to the conditions of use, refuse additional mailing.

We need nginx to understand the variable $connection_upgrade, necessary for websocket proxying, but not natively configured in nginx. So we will edit nginx general configuration file.

```bash
sudo nano /etc/nginx/nginx.conf 
```

Add the text below into the HTTP block.

```bash
            map $http_upgrade $connection_upgrade {
                    default upgrade;
                      ''      close;
            }
```

Edit the website nginx configuration again. Certbot updated the file itself when you ran the command, so it will look different than how it looked when you changed it a few steps earlier.

```bash
sudo nano /etc/nginx/sites-available/pokemon-showdown-client
```

The folder in which certbot put your certificates SHOULD be named after the first domain you input in the certbot command. If you followed this guide perfectly, it should be [CLIENTDOMAIN]. If you switched the order in the command, it’s [SERVERDOMAIN]. Adapt yourself if that’s the case. Easiest way to check is to read your config file before you delete its content, the certificates location are already there. Again, delete everything in the file before you paste the text below.

```bash
server {
    listen 80;
    server_name [CLIENTDOMAIN];
    return 301 https://$host$request_uri;
}

server {
    listen 80;
    server_name [SERVERDOMAIN];
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name [CLIENTDOMAIN];

    ssl_certificate /etc/letsencrypt/live/[CLIENTDOMAIN]/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/[CLIENTDOMAIN]/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        root /var/www/pokemon-showdown-client/play.pokemonshowdown.com/;
        index testclient.html;
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }

}

server {
    listen 443 ssl;
    server_name [SERVERDOMAIN];

    ssl_certificate /etc/letsencrypt/live/[CLIENTDOMAIN]/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/[CLIENTDOMAIN]/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_read_timeout 86400;
    }
}
```

Reload nginx to reflect the new configuration.

```bash
sudo systemctl reload nginx
```

## 7 - Make a PS! service... and start it !
**PS! as a service will allow you to have it running automatically on reboot.**

Create a service for it in systemd. It will allow you to use showdown as a service, and use commands like stop, start etc. just like we do with nginx in this guide.

```bash
sudo nano /etc/systemd/system/showdown.service
```

Paste the text below in the file. Note : if you decided earlier to use /var/lib/ as your location for pokemon-showdown, edit this file accordingly.

```bash
[Unit]
Description= the PS! server
After=multi-user.target

[Service]
WorkingDirectory=/var/www/pokemon-showdown/
User=showdown
ExecStart=/var/www/pokemon-showdown/pokemon-showdown start
Type=simple

[Install]
WantedBy=multi-user.target
```

Reload system manager configuration so that it acknowledges the new file. Enable your new service to make it start automatically on server restart.

```bash
sudo systemctl daemon-reload 
sudo systemctl enable showdown
```

Start your server.

```bash
sudo systemctl start showdown
```

Wait a bit, the server can take ~30 seconds to start. If you’re unsure, use `sudo systemctl status showdown` and see if it’s listening on ::8000 or not yet.

## On your browser, navigate to [CLIENTDOMAIN].

## Congrats, your PS! client+server combo is fully setup :] !

Sources:

[SSL configuration on Ubuntu22.04](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu)
[PHP and Nginx configuration on Ubuntu22.04](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu)
[Understanding how Nginx reverse-proxy works](https://gist.github.com/gmolveau/5e5b0bd2773100d85d9302d0fa96632d)
[Official Pokemon Showdown README](https://github.com/smogon/pokemon-showdown/blob/master/server/README.md)
[Official Pokemon Showdown client README](https://github.com/smogon/pokemon-showdown-client/blob/master/README.md)