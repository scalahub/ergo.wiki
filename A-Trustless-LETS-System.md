LETS is aimed at developing a local economy and is usually used by people of a locality in the vicinity of each other. A committee managed LETS system is described at [this link](https://github.com/ergoplatform/ergo/wiki/A-Local-Exchange-Trading-System-On-Top-Of-Ergo). We call such a system a _managed_ or _permissioned_, since it depends on a trusted committee. Here we describe a **trustless** LETS system, i.e., one where there is no management committee. 

A LETS system involves several parties that agree to use some form of "local currency", usually pegged to the country's main currency at a 1:1 rate. Assume that our LETS is based in a fictitious country whose currency is called a **Greckle**, and the exchange is done in "local Greckles", which are considered to be equivalent to national Greckles.

Each user in LETS has an _account_, which contains the Greckle balance of that user. On joining, each user has a balance of zero. The balance is stored in a (possibly decentralized) ledger. An interesting feature of LETS is that a user with zero balance can also "withdraw" money, but only for paying another LETS user. 

As an example, Alice with zero balance wishes to purchase one liter of milk for 2 Greckles from Bob who is also a member of LETS with zero balance. She transfers 2 Greckles from her account to Bob's, making her balance -2 and Bob's +2. Bob can then use them to buy goods or services from another LETS user. 

In the 
