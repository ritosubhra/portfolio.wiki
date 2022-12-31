# How to Create an EVM Compatible Blockchain Bridge

As siloed systems, tokens in Ethereum wallets cannot be used in other blockchains like Solana, Avalanche, or Polkadot. Interoperability between multiple blockchains is the main problem to solve in the blockchain industry. Ethereum Virtual Machine (EVM) compatible blockchain bridge aims to solve this issue. This article will guide developers on how to create an EVM-compatible blockchain bridge using the most popular blockchains, Ethereum and Polkadot. 

## What is an Ethereum Virtual Machine (EVM)?
EVM allows the developers to create smart contracts to make the process decentralized. It is a hosting site where dApps and smart contracts interact to make the process open and transparent. EVM also helps monitor multiple smart contracts. 

## Why Are EVM Compatible Bridges Important?
Bridges allow different blockchains to interact with one another instead of keeping the system siloed. This cross-chain compatibility is the essence of the Decentralised Finance (DeFi) Application. For example, customers always find a better rate when they want to use an American credit card to make a purchase outside America. The bank charges can be higher, but this cross-chain compatibility helps to reduce the costs for such transactions. 

## How to Create an EVM Compatible Blockchain Bridge?

In this article, you will learn a step-by-step process of a very simple bridge that process two tasks:
* When the wallet receives tokens on the Ethereum side, it mints new tokens on the Polkadot side (destination side) for the same user.
* When the bridge wallet receives tokens on the Polkadot side, it burns the token and transfers back the same token to the user. 

The 3 parts of this projects are:
1. **Smart Contracts**: You need two ERC 20 tokens for each blockchain to create and deploy smart contracts. 
1. **Web App**: Users interact with the Web App to transfer the tokens. It is mainly written using vue.js and ethers.js.
1. **Backend Task**: It is a process of keeping everything automated in the backend. It is mainly written in JavaScript. 

## Requirements
* You will need to use Node.js / NPM.
* You will need access to nodes in different chains.
* You will need some tokens to pay for the smart contract deployments and bridge transactions.

## Tasks Overview
**1.	[Create two ERC20 token contracts for the Ethereum chain and destination chain](https://github.com/ritosubhra/portfolio/wiki/Home/_edit#task-1-create-erc-20-token-contracts-for-ethereum-chain-and-destination-chain)**

**2.	[Deploy contracts on the testnets](https://github.com/ritosubhra/portfolio/wiki/Home/_edit#task-2-deploy-contracts-on-the-testnets)**

**3.	[Create a frontend Web App to transfer tokens](https://github.com/ritosubhra/portfolio/wiki/Home/_edit#task-3-create-frontend-web-app-to-transfer-tokens)**

**4.	[Create a backend job to run the process](https://github.com/ritosubhra/portfolio/wiki/Home/_edit#task-4-create-a-backend-job-to-run-the-process)**

## Task 1: Create ERC 20 Token Contracts for Ethereum Chain and Destination Chain


* Use Node.js to create two ERC 20 tokens for the Ethereum side and Polkadot (destination chain) side. 


* Create a folder named ‘sample’ to hold the project.


* Create two files (Origin.sol and Destination.sol) inside the ‘sample’ folder.


* **Create Origin.sol**
It is an ERC 20 token for the ETH side. You need to create a symbol, initial supply, and token name. For this project, the token name is ZeeveDollars, and the symbol is ZEVD.

(add code snippet)



* **Create Destination.sol**
It is an ERC20 burnable token for the Polkadot side. You need to use mint () and burnFrom () methods to mint and burn the tokens. Now name the destination token as DZeeveDollars or D-ZEVD. It does not have an initial supply because users will mint ZEVD tokens from the Ethereum side to mint D-ZEVD tokens. 

(add code snippet)

## Task 2: Deploy Contracts on the Testnets
* Use the tokens (requirement 3) to configure and deploy the smart contract on the target. 


* Create a .env file to load the value.
(add code snippet)


* Deploy two smart contracts by creating two scripts:
_sample/scripts/depOrigin.js _
_sample/scripts/depDestination.js_


* _Create depOrigin.js_ for the Ethereum side. You need to put a few parameters like token symbol, name, and initial supply. 


* _Create depDestination.js_ for the Polkadot side. You do not need any parameters.  

If successful, you will find the following code in the console.
(add code snippet)

You need these contracts address in the following steps. 

## Task 3: Create Frontend Web App to Transfer Tokens
Creating a web app is a complex process. Read this guide (link to an article on web app creation) to learn more about the step-by-step process of building a web app. For this project, go through the following steps:


* Create two pages using vue.js application: originchain.vue and destinationchain.vue
Here is the code of the originchain.vue file that transfers ZEVD token. You need lots of variables like contract address, bridge wallet address, etc.

(add code snippet)
 
* Here is the code of the destinationchain.vue file that triggers the transfer of the D-ZEVD token. 

Now you can transfer tokens from the user's wallet to this bridge wallet. 

## Task 4: Create a Backend Job to Run the Process

You need a backend job to run the following process smoothly:
1. When this bridge wallet receives ZEVD tokens from the Ethereum side, it must mint a new Polkadot token on the destination side. It also sends them to the same user.
1. When this bridge wallet receives D-ZEVD tokens on the destination side, it must burn the tokens and transfer ZEVD tokens from this bridge wallet.


* To store the code, create a backend file in the ‘sample’ folder.

* Some variables like token contract addresses, WebSocket endpoint, and bridge wallet need to be configured in a .env file. 

* Start a Transfer event listener to identify a bridge transaction. Here is the code
(add code snippet)

* If the transfer events of ZEVD and D-ZEVD tokens match the bridge wallet address, proceed with ‘mint,’ ‘burn,’ or ‘transfer’ operations. 

* Create the following mintTokens method when the bridge wallet receives ZEVD from the Ethereum side. The following code helps to mint the same amount of D-ZEVD tokens on the destination side. 

(add code snippet)

### Apply the following methods for the destination side. 


* Apply the approveBurn () method to authorize the burning. Here is the code for the method:
(add code snippet)


* Apply the burnFrom () method to burn tokens on the destination side. Here is the code for the method:
(add code snippet)


* Apply the transfer () method to transfer tokens on the Ethereum side of the bridge. Here is the code for the method:
(add code snippet)

### Watch a Step by Step Video
Here is a video to make the journey easier for you.

(Import a step-by-step video of the process)

## Check the Ethereum-Polkadot Bridge
After completing all these complex steps:
* Start the backend process with npm start.
* Start this Web App with npm run dev.
* Check the process for bugs and errors.
* Before launching the Web App, check if the bridge is working properly through different modes of beta testing. 

## (Brand Name) is the Leading Blockchain as a Service Platform

The bridge plays a vital role when interoperability and scalability negatively impact the blockchain industry. (Brand Name) comes with a solution to help blockchain startups, and enterprises build, deploy and manage decentralized apps and blockchain networks. It is a low code automation platform that helps in advanced analytics and monitoring of networks and nodes. It supports Decentralized Finance (DeFi) space with trusted nodes, storage, and smart contracts. For more details, schedule a free call with a DeFi specialist.


 

