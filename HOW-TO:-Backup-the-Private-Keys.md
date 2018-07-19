### Private Keys

Private Keys are the ultimate backup to the coins in your wallet. Wallet.dat can be secured with a password that does not allow restoring without that password. Private keys can be restored without a password.  Each address generated will have a separate private key.  This is all done through the debug console which can be found under Tools -> Debug Console 
See how to get to the Debug Console [HERE](https://lh3.googleusercontent.com/-Nk0vJcmc-Pw/Wx_pfC8gEBI/AAAAAAAAB8I/XvObXJbd52YPzSyxg_szY21fe0pGfGQlgCHMYCw/s0/2018-06-12_10-40-35.gif)

As you have encrypted your wallet, you now need to unlock it from within the console to perform these additional tasks, so type:
`walletpassphrase yourpasswordhere 600 `

* Replacing yourpasswordhere with your own strong password you created when encrypting the wallet.
* The 600 part is the number of seconds before the wallet autolocks after entering the command above and equates to ten minutes.


After the wallet is unlocked in console type: listaddressgroupings

This will list all the addresses associated with the Slate wallet. All slate addresses will start with s.

![](https://lh3.googleusercontent.com/-_PTt9QRv-TA/W1Cydo8JscI/AAAAAAAAC3M/nnSkD_J5eScOhPv3lF9VGe91_y88ZUcugCHMYCw/s0/chrome_2018-07-19_10-47-01.png)


While still in console type: 
* dumpprivkey <yourslateaddress>
The console will now output your private key for that address. Repeat the process for all your addresses and store the private key somewhere safe (away from your computer on a couple of backups). If you get the error: Error: Please enter the wallet passphrase with walletpassphrase first. (code -13) you need to unlock your wallet from console with walletpassphrase command.


