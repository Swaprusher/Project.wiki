
## Registration

Go to [Swaprusher Sign up](https://admin.swaprusher.com/sign-up)

once you sign up proceed to Swaprusher Dashboard.

Go to Swarprusher [Setting](https://admin.swaprusher.com/pages/settings)

Select The **Blockchain Tab** 

![](https://swaprusher.com/Github/Blockchaintab.png)

## How to Generate Main Wallet Address:

![](https://swaprusher.com/Github/Mainwallet1.png)

You can use [Metamask](https://metamask.com) or any other Ethereum wallet address.

We will user metamask as an example.
Go to metamask select **Network** then choose **Custom RPC**

![](https://swaprusher.com/Github/metamaskselectnetwork.png)


## Custom Network Config ON Metamask:

![](https://swaprusher.com/Github/Scr5.png)

Network Name: SwapRusher

New RPC Url:  https://rpc.swaprusher.com:7545

ChainID: 1024

Currency Symbol: (can be any) Optional

Block Explorer URL: https://explorer.swaprusher.com


***
Once the Metamask config is complete, 

Copy the address from clipboard

![](https://swaprusher.com/Github/Copytoclipboard.png)

and paste to Swaprusher Main Wallet 

![](https://swaprusher.com/Github/Scr66.png)

***

Next step is to install Nginx or any other Web Server as desire.
_We will use Nginx Web Server as an Example._

## How to install Nginx

For RHEL/CentOS 
`yum -y install nginx`
 
For Ubuntu/Debian 
`apt -y install nginx`

## SSL Configuration for domain.

Next Step we will need the RPC domain with https:

You can use any SSL provider for generate SSL for the RPC domain.

Once You have done the Nginx config and RPC domain linked to https
we will proceed to setup AMS Server.

***
## How to setup AMS Server:

For this part:

![](https://swaprusher.com/Github/Scr77.png)

Before installation you will need to have nodejs setup. 

You can refer here to download [NodeJs](https://nodejs.org/en/download/).  
Prefer Version 16.

For RHEL/CentOS  
`curl -fsSL https://rpm.nodesource.com/setup_16.x | sudo bash -`

Ubuntu/Debian 
`sudo apt install -y curl`
`curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -`

You will need AMS Server Script to join SwapRusher network.

Download this File [example_of_amsserver.zip](https://swaprusher.com/Github/example_of_amsserver.zip) and launch installation.

**How to Install:**

_Example of bash script of installation_

```
# create folder for server
mkdir amsserver
cd amsserver
# download
wget https://swaprusher.com/Github/example_of_amsserver.zip
#unpack
unzip example_of_amsserver.zip
npm install
```

once you done installation of AMS Server, You will need bitcoin core install on server in order to run.

Example how to start Bitcoin Core:

`bitcoind -datadir=/Data/bitcoin/wallet/ -rpcuser=rpc -rpcpassword=2sjjwjbBYwbwvvueiriti`

once Bitcoin Core launch, you will need to  change the credential for connect to the bitcoin core RPC.

in this file rpc_methods.js they must change the credential for bitcoin core

![](https://swaprusher.com/Github/Scr8.png)

_Remember to change Credential of the bitcoin core_

![](https://swaprusher.com/Github/Scr13.png)

After change the credential, you are good to start.

How to start AMS Server

`node server.js`

for autorun we recommend used PM2 (https://pm2.keymetrics.io/)

***
For security reason we use client SSL Certificate Authentication to connect out AMS Network.

## Client Side Authentication Step
[What is a client side certification?](https://github.com/Swaprusher/Registration/wiki/What-is-a-Client-Side-Certificate%3F)

## How To Generate User Certificate

![](https://swaprusher.com/Github/Scr9.png)

_**We will use Client-Side Certificate Authentication with nginx config**_

Example to Generate

Command: `openssl genrsa -out user.key 4096`

![](https://swaprusher.com/Github/Scr10.png)

***

Command: `openssl req -new -key user.key -out user.csr`

![](https://swaprusher.com/Github/Scr11.png)

***

Command: `partylikemeog@og1:~/user_cert$ cat user.key `

![](https://swaprusher.com/Github/Scr12.png)

open in notepad user.key and put in User Key
Copy and paste at

![](https://swaprusher.com/Github/Userkey.png)



open in notepad user.crt and put in User Certificate
Copy and paste at



![](https://swaprusher.com/Github/UserCertificate.png)



Then Press SAVE. Everything is Complete, To check everything is setup correctly
this is the Example of Nginx Server Config.


```
  server {
        
        listen [::]:443 ssl ipv6only=on; # managed by Certbot
        listen 443 ssl; # managed by Certbot

        ssl_certificate /etc/letsencrypt/live/ domain.com /fullchain.pem; # managed by Certbot
        ssl_certificate_key /etc/letsencrypt/live/ domain.com /privkey.pem; # managed by Certbot

        include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot

        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
        ssl_client_certificate /etc/nginx/ssl/ca.crt;
        ssl_verify_client optional;

        root /var/www/html;

        index index.html index.htm index.nginx-debian.html;
        
        server_name domain.com ; # managed by Certbot


        location /rpc {
        
                if ($ssl_client_verify != SUCCESS) {
                        return 403;
                }
                
                proxy_set_header   X-Forwarded-For $remote_addr;
                proxy_set_header   Host $http_host;
                proxy_pass         http://localhost:3000;
        }

        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }

   }

```