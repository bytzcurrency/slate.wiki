Sometimes is it necessary and easy to resynchronize the blockchain source to your wallet using a physical file rather than the internet to download, this saves a lot of time and bandwidth (with an up to date bootstrap file) not having to deal with network bottlenecks and also assure you have an up to date version, and fast.

It is very easy to apply the bootstrap and update your wallet, just follow the steps from here:

1. Download the latest bootstrap file from: **< >**
1. Shutdown your QT or Daemon wallet / node
2. Navigate to the data directory.

**Where is the data directory?**

- Windows: %APPDATA%\Wagerr\

  (Windows users can copy %APPDATA%\Wagerr into the search pane and press return)

- Linux: ~/.wagerr/
- Mac: ~/Library/Application\ Support/wagerr/

6. Copy the bootstrap.dat file into the data directory of the wallet / node
7. Restart the wallet / node, it will then reindex the blockchain files.
8. After fully synced you can restart the wallet and use in the normal way. 