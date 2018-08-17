**Introduction**

The SLATE currency transaction and payment system includes the privacy focused Zerocoin Protocol. This enables anonymous storage and spending of SLX coin by way of Zero-Knowledge Proofs.

**How does it do this?**

Let's think of the SLATE network in layers: the first layer consists of basic, transparent pseudonymous transactions, and built on top of that is a more complex, privacy layer.

Zerocoin thus offers anonymity by providing a separate (from the blockchain) integrated mixing service - zSLX can be converted from regular SLX and stored or sent anonymously with the same functions as normal.

You can see this from the 'Privacy' tab in the wallet. 

![Zerocoin local and global network supply pool](https://i.gyazo.com/a06be8bd4904883361ad8dd944b782ea.png)

The visible layer of SLX can be transferred to the Private 'pool' by Minting Zerocoin manually using the 'Mint Zerocoin' button or commands from the console. After inputting an amount to mint and clicking the Mint Zerocoin button, the wallet will ask for your passphrase, (if not already unlocked for internal wallet functions) and then after some computational time the zSLX will need to confirm, then will be made available in your local supply*

**IMPORTANT**

*Any zSLX you own is stored within the wallet.dat file (with Version 1 of zSLX), you cannot dump or export the private keys as you would for a normal visible address held in your wallet - this makes it very important to have adequate backups of your wallet.dat file in case of data loss, if that happens and the wallet.dat is inaccessible, then your zSLX will be too.

**With Version 2 of SLX Zerocoin the private keys can be backed up, more info on this process will be made available in time once V2 zSLX is released. 

You can back up the wallet.dat file easily from the File > 'Backup wallet' menu.


![SLX wallet.dat backup](https://i.gyazo.com/687263f5cf59206370550fc70ce985e0.png)

**How do I take part in Zerocoin and its functions**

On a newly installed wallet, a set amount of 10% of your total supply zSLX will be minted by the wallet automatically, you can change this percentage and the preferred denominations that the zSLX are minted at.

**Manual minting with the QT**

From the QT GUI wallet, open the Privacy tab, enter the amount of SLX you would like to mint from your SLX balance - you can use coin control to select the inputs too. Once you are happy with amount and settings, click the 'Mint zerocoin' button, some computational activity will occur and then after this the zSLX will be made available after confirmations*


![Minting zSLX](https://i.gyazo.com/20edfc127d15c5892bf4ec81886825e8.png)

**Manual minting with the daemon**

Unlock the wallet with:

`./slate-cliwalletpassphraseYoupassphrase 600`

Then do:

`./slate-cli mintzerocoin <desired amount>`

Hit Return on the keyboard, some background computer operations will occur, then after completion the zSLX will be made available after confirmations on the blockchain*



*With larger amounts, sometimes this may take some time whilst other successive mints are made on the network to keep up the global supply and demand chain.

**Do I have to take part in the Zerocoin minting and network operations?**

Taking part is not mandatory - you can turn off Zerocoin in the settings via the GUI wallet..


![Zerocoin settings](https://i.gyazo.com/ea38f8d109ab76c2789808168283f8c1.png)

If running the daemon, add the following lines to the slate.conf file

enablezerocoin=0<br>
zerocoinpercentage=0

..then restart the instance.

**If you have Zerocoin unconfirmed in the local Zerocoin pool, you can turn off minting functions and send the zSLX when confirmed on the network later - sometimes the zSLX takes time to be made available, this is because other mints need to be made available in the Global Zerocoin pool to keep the supply topped up to be ready for the next zSLX conversions**

**Spending Zerocoin**

Open the console and then:

`/slate-cli walletpassphrase Yourpassphrase 600`

Then do:

`./slate-cli spendzerocoin 1 false false Amount "Destination Address"`

As in syntax:
<amount> <mintchange> <minimizechange> <seclevel> <address>

![SLX Zerocoin](https://i.gyazo.com/f7ce980d8da5a5eca58d68135b896792.png)

After some time and confirmations on the blockchain, the SLX will be made available in the address that was inputted.
 
 
 


