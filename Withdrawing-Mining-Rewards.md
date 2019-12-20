## This tutorial is to help miners withdraw any Ergs mined.

This article is applicable to you if you followed the original "Getting started with mining Ergo on mainnet" guide. That is, if you started a node with a config file that had `pubkeyHex` generated via the miner. This article will explain how to determine if any coins were mined by your miner and how to withdraw any coins to another address of your choice. 

## On keys and addresses

There are a number of different key formats as follows:
1. The mining software and the part of the node that enables mining use a Base16-encoded "raw" public key, which is just an encoded serialised point on elliptic curve. The node access this via the `ergo.node.miningPubKeyHex` setting in the config). This key is enough for the miner  (which can then avoid supporting Base58, address creation, etc). 

2. A node's wallet shows **Pay-to-Public-Key (P2PK)** addresses, which start with `9`. These addresses contain not only an elliptic curve point but also the network prefix and a checksum, as in P2PK/P2PKH addresses of Bitcoin.

3. Then there is the `mining/rewardAddress` API method, which is intended for external tools that want to generate block candidates. This returns something like `88dhgzEuTXaSfKEbxfa6vghvEGdBH39sn9h7As2Y2Z6SGd8bKXCXmRLY5JtU4g4RYBP4WcZWb3JwjXDK`, which is a special script to pay a miner in encoded form.

For mining and the remaining tutorial, we only need to know the first one. All a miner needs to ensure is that the `pubKeyHex` parameter is set correctly in the node config and the mnemonic generated from the miner is saved.

## Reset Wallet and Node

If you believe that you have mined coins but are not able to see them on the node's wallet, then you may need to reinitialise the wallet and resync the blockchain. Note that setting `pubKeyHex` in the node's config does not initialise the wallet. Thus, the node does not (yet) process transactions mined by `pubKeyHex` even though this is the key it uses for generating the block candidate. If you initialised the wallet with the correct mnemonic after some time, then its possible that you may not see all the rewards because the wallet will not know about relevant transactions before it was initialised. The following can be performed on any computer, not necessarily the one where miner is running. 

1. Ensure that the node is stopped
2. Delete the `.ergo` folder
3. Follow the steps of the tutorial that describes how to [Set up a full node](https://github.com/ergoplatform/ergo/wiki/Set-up-a-full-node), which describes how to run the node for the first time. However, skip the step for wallet initialisation, since we will do that differently. 

Immediately after the node is running, go to [http://127.0.0.1:9053/panel](http://127.0.0.1:9053/panel) to visit the landing page of the node (the 'panel'). 

Copy the mnemonic sentence from the `config.json` of the miner software and paste it into the "Mnemonic" field in the Restore-wallet form. Enter a secure wallet password. Leave the Mnemonic password empty (it is only for advanced users). Refer to the figure below.

![Set mnemonic sentence](https://user-images.githubusercontent.com/23208922/71127599-66a37c00-2211-11ea-9b9e-9a69ac80c306.png)

After the wallet has been successfully restored from the mnemonic sentence, you will see a confirmation as shown in the figure below.

![successfully restored confirmation](https://user-images.githubusercontent.com/23208922/71127600-673c1280-2211-11ea-95eb-7c775c59180d.png)

## Ensure that node is synced

Let the node sync with the network. Once the node is synced, which could take several hours, you will be able to see the balance. While the node is syncing, the panel will show "Active synchronization" (see the image below).

![active synchronization](https://user-images.githubusercontent.com/23208922/71128146-94d58b80-2212-11ea-9010-5b61a91e8549.png)

After the node is fully synced, the text will change to "Node is synced", as show below.

![synced](https://user-images.githubusercontent.com/23208922/71143303-12fc5700-2240-11ea-9ba0-d83db8686df3.png)

## Check wallet balance

Once the node is synced, use the wallet API in the panel to see your balance, as shown below. If you have mined something, the balance should be non-zero.

![check balance](https://user-images.githubusercontent.com/23208922/71127598-66a37c00-2211-11ea-9d53-f6d7738d1726.png)

## Sending the funds elsewhere

If there is a non-zero balance, you can send Ergs to any other address using the panel as shown below:

![send ergs](https://user-images.githubusercontent.com/23208922/71129066-a28c1080-2214-11ea-9806-7d768059980a.png)



