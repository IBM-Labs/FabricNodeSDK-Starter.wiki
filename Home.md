Welcome to the Creating and Deploying Blockchain Network using Hyperledger Fabric Node SDK wiki!

# Short Name
Creating and Deploying a Blockchain Network using Hyperledger Fabric Node SDK
# Short Description
Build a network using scripts

# Offering Type
Emerging Tech - Blockchain

# Introduction

The Hyperledger Fabric SDK for Node.js is designed in an Object-Oriented programming style. Its modular construction enables application developers to plug in alternative implementations of key functions such as crypto suites, state persistence store, and logging utility.he It provides an easy to use API to interact with a Hyperledger Fabric blockchain from a Node.js application. It provides a set of APIs to register and enroll new network clients, to deploy new chaincodes to the network, and to interact with existing chaincodes through chaincode function invocations and queries. This first in the Building a Blockchain application using the SDK series will demonstrate how to create and deploy the network.

# Authors
- Ishan Gulhane

# Code
- https://github.com/IBM/BuildingABlockchainApplicationOutsideofComposer/wiki/_new

# Demo
N/A

# Video
TBD

# Overview
Developers often have different preferences in the way they build applications. Some like using a graphical user interface that steps them through the process of building applications and others like to do it via command line interface.  Hyperledger supports both methodologies and in this pattern, users will have the opportunity to learn how to begin the process of building a Hyperledger Blockchain application using the Hyperledger Fabric SDK API. The SDK supports Node and Python. This pattern will focus on the Node version. After you deploy the network, you will have created 2 certificate authorities, 2 peers, 1 orderer and 2 couchDBs to hold the ledgers.  <_can add this once we create the second pattern_: Once you complete this pattern, you can move onto learning how to use Couchdb as a statestore for storing the ledger>

## Flow

![Workflow](https://github.com/IBM/CreatingandDeployingBlockchainNetworkUsingHyperlederFabricNodeSDK/blob/master/images/Pattern1-Build-a-network.png)

* Issue a git clone https://github.com/IBM/BuildingABlockchainApplicationOutsideofComposer.git. 
* Issue the command build.sh.  The Blockchain get created.

# Included Components
  * [Hyperledger Fabric V1.0](https://www.hyperledger.org/projects/fabric?cm_mc_uid=56476701007714999647300&cm_mc_sid_50200000=1501558767)
  * [Hyperledger Fabric SDK for node.js](https://fabric-sdk-node.github.io/)
  * [Go](https://golang.org/)
  * [Docker](https://www.docker.com/get-docker)
  * [Docker Compose](https://docs.docker.com/compose/overview/)

# Technology

* [Blockchain](https://developer.ibm.com/code/technologies/blockchain/)
* [Hyperledger Fabric V1.0](https://www.hyperledger.org/projects/fabric?cm_mc_uid=56476701007714999647300&cm_mc_sid_50200000=1501558767)

# Links

* [Hyperledger Fabric](https://www.ibm.com/blogs/blockchain/category/blockchain-developers/hyperledger-fabric/)
* [Accelerating time to value](https://www.ibm.com/blogs/insights-on-business/government/fabric-composer-accelerating-blockchain-time-value/)
* [Create a To-do list using Hyperledger Fabric V1.0](https://developer.ibm.com/code/journey/create-a-to-do-list-app-using-blockchain/)
* [Deploy an Asset Transfer App on Hyperledger Fabric V1.0](https://developer.ibm.com/code/journey/deploy-an-asset-transfer-app-using-blockchain/)
* [Decentralized energy with Hyperledger Composer](https://developer.ibm.com/code/journey/decentralized-energy-hyperledger-composer/)
* [Create your first Blockchain network using Hyperledger Composer](https://developer.ibm.com/code/journey/build-a-blockchain-network/)
* [Integrate your Blockchain with anything using Hyperledger Composer and NodeRed](https://medium.com/@CazChurchUk/integrate-your-blockchain-with-anything-using-hyperledger-composer-and-nodered-4226676f7e54)

## Blog post

I have successfully created and deployed several Hyperledger Fabric Application models using the Hyperledger Composer tooling.  Now, I am up for the challenge to try to do that by using the Hyperledger Fabric client SDK for Node.js.   I found out that there are two SDKs supported by the Hyperledger, Node and Python.  This pattern is the first in a series that will be created to help developers build an application that connects to an iOS application.  We will start simple by building and deploying the network and will work up to enhancing the Blockchain application scaling it and connecting it to the IoT Platform service to perform analytics processing.  Happy chaining!