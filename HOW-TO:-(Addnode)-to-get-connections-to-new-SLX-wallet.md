**Addnodes**

When installing the Slate SLX wallet and nodes, after a time, if the blockchain stops syncing, there may be a need to add some connection information into the wallet configuration to gain active connections from the network and then you will auto discover other peers, and they will in turn discover you. The information will be relayed across the SLX network and full connection will be made.

**How do I know if I need to do this?**

After installing the wallet and sometime later, perhaps 30 minutes without a connection or more, you will see the wallets states there is no blockchain source started at the bottom on sync progress bar.

![No block source available](https://image.ibb.co/iCy0zJ/ssss.png)

**Ok How do I do this?**

Open the wallet configuration file from the Tools > Open Wallet Configuration file

Copy across the basic wallet funcion lines: 


addnode=
staking=1
rpcuser=	
rpcpassword=
rpcallowip=127.0.0.1

Get a good nodes IP address and copy to the addnode line, after the = (There are working addnodes at the bottom of this article).
Add your unique RPCPASSWORD AND RPCUSERNAME FOR WALLET SAFETY
Add the staking line if your wallet is not running a masternode

Save the slate.conf file then restart the wallet. After some time you will start seeing connections to the network:

![SLX addnode](https://image.ibb.co/euwTKJ/Slate_SLX_Addnode.gif) 

Once you are fully synced, go back into the Wallet Configuration File and remove the addnode lines as they are no longer required and tie up connections that may be needed by others.

**Working Addnodes**

104.207.148.47:37415 

159.69.45.171:37415 

35.237.71.246:37415 

45.32.222.136:37415 

45.76.17.3:37415 

8.6.193.240:37415 

63.209.35.138:37415

