Welcome to the Registration Guide.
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

Change Credential of the bitcoin core

in this file rpc_methods.js they must change the credential for bitcoin core

![](https://swaprusher.com/Github/Scr8.png)


***
## Client Side Authentication Step
What is a Client-Side Certificate?




We will use Client-Side Certificate Authentication with nginx config


## How To Generate User Certificate

![](https://swaprusher.com/Github/Scr9.png)