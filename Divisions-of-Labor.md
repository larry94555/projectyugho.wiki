The Yugho Ecosystem consists of four layers that divide up activity.

**1.  Systems Layer**

This is the foundation for the decentralized system.  It provides the system services which include:

* Support for decentralized Identifiers: https://www.w3.org/TR/did-core/

This will be used for n-factor authentication which is used in disputes related to identity.  Private keys are still used but they are always associated with a decentralized identifier which can then be used to dispute a transaction or to change the private key/public key.

* Support for P2P node management using Kademlia: https://pdos.csail.mit.edu/~petar/papers/maymounkov-kademlia-lncs.pdf

Any node can join the Yugho network.  Kademlia manages nodes and regularly checks for the reliability of its nodes.

* Support for a reliable messages system

The reliable message system is a Message Blockchain.  It contains all messages for the last n years.  The mechanism is that n nodes have been selected as validators (this selection is based on reputation and lasts for a certain period whereby the nodes select the next nodes to serve as validates in the next period).  The nodes verify that initiator signed the message request, the message fee is included, and that the Message Blockchain for all validator nodes is the same.  Once validated in this way, the validated message multisigned by all the validators is broadcast to all nodes.  Implicit in the broadcast is information confirming the transaction and also validating the messages in between.  

At any point, any node can poll to get the latest messages.  Each confirmed message block includes a reference to a previous set of validators.  In this way, the node can request the current validators which are returned based on the following algorithm (if node in question is not a current validator, it can send a request to its successor validator -- the last step for a validator node is selecting its successor which it can then forward the same request including the initiator.  Eventually, in this way, the request gets to a current validator which can broadcast the latest message block including information for retrieving the previous message blocks.

* Support for disputable transactions

All transactions or disputes are messages.  By receiving updates through kademlia or being able to poll the latest messages in a regular basis, it is possible to initiate a transaction, confirm a transaction, or dispute a transaction.  Each of these details are implemented through the message system and can be derived from the message block.

* Support for transparent, state-based contracts

All transactions and disputes are relative contracts.  For Yugho, these are state machines.  Contracts are managed in a contract repository and contracts can at any time be updated so long as participants agree to the new contract.  All contracts are governed by a general contract which under certain conditions allows individuals to dispute a transaction independent of its contract details.

* Support for Yugho currency (Spinoza Coin) which is the basis for all fees and all payments.

Nodes in good standing are entitled to a regular payment of Spinoza Coin.  In general, the transaction fee should be as low as possible.  The goal is to find a balance between keeping the payment low and giving trusted nodes an incentive for uptime.

* Support for currency token system.  

Spinoza Coin is the general coin for Yugho.  Other coins are created by a given service.  The credit system allows users to purchase tokens.   Tokens have a definite value in some currency and they do not change value.  They are not meant as anything more than a credit.

* Decentralized Token Purchasing System

Tokens are purchased form individuals who provide a guarantee that the token can be refunded at any time.  I have not yet worked out the exact details for this.  I need to do more research on the proposals for decentralized exchanges to understand how they will work.

* Decentralized Exchange

The tokens can be used to purchase spinoza coin, to send messages, or to purchase a product available, or to list a product that is available for purchase.

**2. Tools Layer **

Tools are created for users to be able to interact with the system.  Tools include the following:

* Wallet

The tool that allows a user to hold tokens, coins, or proof of purchase.  

* Application User Interface

The tool that allows non-technical users to create a store front either in the exchange which is decentralized or on a domain that is hosted. 

* Any other value add

This could be tools for sending out broadcasts, receiving broadcasts, receiving notifications, or initiating disputes.  The tools layer is the value add by third parties to support users.

** 3. Application Service Layer **

This layer can be used to build store fronts and hosted sites.  In theory, tools should make this possible in ways analogous to the centralized web.  The major difference is that instead of working with a centralized organization, we are a decentralized network of peers that have mechanisms in place for disputes and identity.

** 4.  User Layer **

This allows a non-technical user who does not want to have a decentralized store front or decentralized web site.  This allows users to participate in Project Yugho.  This allows users to send or receive money, purchase coins, make purchases on the exchange, or list items on the exchange.

