
## Registration

Go to [Swaprusher Sign up](https://admin.swaprusher.com/sign-up)

once you sign up proceed to Swaprusher Dashboard.

## How to Generate Main Wallet Address:

Go to Swarprusher [Setting](https://admin.swaprusher.com/pages/settings)

Select The **Blockchain Tab** 

![](https://swaprusher.com/Github/Blockchaintab.png)

How To Generate Main wallet address: 

![](https://swaprusher.com/Github/Mainwallet.png)

You can use [Metamask](https://metamask.com) or any other Ethereum wallet address.

We will user metamask as an example.
Go to metamask select **Network** then choose **Custom RPC**

![](https://swaprusher.com/Github/metamaskselectnetwork.png)

Next step is to install Nginx or any other Web Server as desire.
Example we will use Nginx as a Web Server.

## How to install Nginx

For RHEL/CentOS 
`yum -y install nginx`
 
For Ubuntu/Debian 
`apt -y install nginx`

## SSL Configuration for domain.

You can use any SSL provider for generate SSL and configurate the server.



***



## Custom RPC Setting:

![](https://swaprusher.com/Github/Scr5.png)

Network Name: SwapRusher

New RPC Url:  https://rpc.swaprusher.com:7545

ChainID: 1024

Currency Symbol: (can be any) Optional

Block Explorer URL: https://explorer.swaprusher.com


***
Once the Custom RPC setting complete, 

Copy the address from clipboard

![](https://swaprusher.com/Github/Copytoclipboard.png)

and paste to Swaprusher Main Wallet 

![](https://swaprusher.com/Github/Scr6.png)


***
## How to setup RPC Server Integration
![](https://swaprusher.com/Github/Scr7.png)

npm install on their deployment server for AMS (Address Management Server)

Download this [example_of_rpcserver.zip](https://swaprusher.com/Github/example_of_rpcserver.zip) and deploy on MS (Address Management Server)

in this file rpc_methods.js they must change the credential for bitcoin core

![](https://swaprusher.com/Github/Scr8.png)

_Remember to change Credential of the bitcoin core_

![](https://swaprusher.com/Github/Scr13.png)

***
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



Then Press SAVE. Everything is Complete, Please wait for us to verify.
