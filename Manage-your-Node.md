# Node Management Considerations

Once the nodes are set up and running you have to monitor while in operation and upgrade them whenever new contracts or new versions of the clients are deployed by the Keep Team.

This section covers the following topics related to the Nodes Maintenance:
- [Best Practices](https://github.com/Estebank97/Keep-Node-Operation/wiki/Manage-your-Node#best-practices)
- [Node Health Verification](https://github.com/Estebank97/Keep-Node-Operation/wiki/Manage-your-Node#node-health-verification)
- [Undercollateralization and Liquidation](https://github.com/Estebank97/Keep-Node-Operation/wiki/Manage-your-Node#undercollateralization-and-liquidation)
- [Nodes Updating](https://github.com/Estebank97/Keep-Node-Operation/wiki/Manage-your-Node#ecdsa-node-updates)
- [Troubleshooting](https://github.com/Estebank97/Keep-Node-Operation/wiki/Manage-your-Node#troubleshooting)
- [Misc Logs & Alerts](https://github.com/Estebank97/Keep-Node-Operation/wiki/Manage-your-Node#misc-logs--alerts)


## Best Practices


### Separate INFURA Accounts

Create one INFURA Project for each Node, so as to see distinct activity per project.
This is a quick and easy way to check that the Nodes are active, but should not be the main way of checking.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/68167410/88484551-07d77b00-cf35-11ea-974e-5dddd0162bab.png">
</p>


### Use diferent Virtual Private Server (VPS) per Node

Although this increases the cost of operation, if there are issues with operations or upgrades, you can distribute the risk better.

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/68167410/88492899-be5a5080-cf73-11ea-972d-715dca658e0c.png">
</p>

## Node Health Verification

### ECDSA Node Maintenance

The main verification you have to do is that the ECDSA node is connected to Peers:

Type: `sudo docker logs ecdsa --since 5m | grep "connected"`

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/68167410/88097681-2668fb00-cb5e-11ea-94d4-c080e20d5a15.png">
</p>

You can also check for Keep Creation, i.e. is your Node participating in the Signing of new Keeps.

Type: `sudo docker logs ecdsa 2>&1 | grep "new keep"`

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/68167410/88484709-30ac4000-cf36-11ea-8baf-3a54b48523b2.png">
</p>

General Log Checking, searching for "connected" peers

Type: `sudo docker logs ecdsa --since 5m | grep "connected"`

<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/68167410/88487822-226a1e00-cf4e-11ea-8351-60cf0a68d968.png">
</p>


## Undercollateralization and Liquidation

There is a serious risk that due to relative price fluctuations of the ETH / BTC pair, your collateral (actually, the collateral of the Keep(s) that you have signed) is not sufficient and you run the risk of Liquidation.
The process is detailed in the [tBTC System Design Document](https://docs.keep.network/tbtc/index.pdf), pages 19-20

This article from Bison Trail, [Keep Active Management](https://bisontrails.co/keep-active-participation/), explains this Liquidation Process and lists several measures that can be taken to avoid this issue.

Currently, the monitoring has to be manual, i.e. verification of ETH/BTC relative price fluctuations and additions of ETH colateral. 

[Latenthero](https://discord.com/channels/590951101600235531/590951101600235533/737707953221664779) created a [Telegram Bot](https://t.me/keep_alert_bot) for alerting when the ETH available for bonding is below a user set threshold. The code for the bot can be seen and eventually repurposed [here](https://github.com/latenthero/keep-alert-bot). It is available for Testnet as of August 2020.

This document provides more details with references to the software code involved: [tBTC risk - liquidation and slashing details](https://hackmd.io/OzIeyWcfTVO69zIF67XCkg). This graph from the document explains the risks well.
<p align="center">
  <img width="800" src="https://user-images.githubusercontent.com/68167410/88967178-0975ab80-d273-11ea-9696-15f2ce8995c5.png">
</p>


## ECDSA Node Updates

From time to time, the Contracts in Ethereum that are used for the Keeps Management may be updated.
In this case you have to do the following:
* Stop the Node --> `sudo docker stop ecdsa`
* Edit the configuration file that lists the contracts "config.toml" --> `nano $HOME/keep-ecdsa/config/config.toml`
* Update the Contracts and Lists of Peers as indicated by the Keep Team
  - For example,this update to contracts and List of Peers was made in June 2020 (in green)

<p align="center">
  <img width="900" src="https://user-images.githubusercontent.com/68167410/88488480-0026cf00-cf53-11ea-9ef6-cf65551f5cb1.png">
</p>

As an alternative of editing, this guide from **Papyasha** [Update Nodes](https://gist.github.com/papyasha/7d97cb53aa1153cc65b0535c2b9f23e3) shows a clean way of updating the Config files by removing and redeploying them. It also includes the link to the original deployment of the nodes with all the necessary details.

## Troubleshooting



## Misc Logs & Alerts

[KEEP BOT](https://discord.com/channels/590951101600235531/709789601459339326/735597811613302855) by StateLayer 

List of bot commands 
Keep Network Bot (StateLayer)
- !keep all : Show all network stats
- !keep price: $KEEP price
- !keep volume: KEEP 24h volume 
- !keep stakers : number of stakers on the network 
- !keep holders: Amount of holders of KEEP 
- !keep staked: Amount of KEEP staked in the random beacon contract 
- !keep stakedropreserve: Amount of KEEP in the stakedrop reserve 
- !keep liquidityreserve: Amount of KEEP in the liquidity reserve 
- !keep beacontransactions: Total number of random beacon transactions
- !keep exchanges : show keep balances in exchanges
- !keep wen ICO? : (Hint, never)

Node Watcher (StateLayer)
 (possible to DM bot!)
- !watcher summary youraddress : various stats about your signing group
- !watcher ethbonded youraddress : Get the balance of ethbonded by your group
- !watcher collateralratio youraddress : collateral ratio of your group
- !watcher help : display available commands
At "youraddress", put the ethereum adress of your signing group.

tBTC Stats (pantsme)
Available commands: !supply, !txs, !holders, !tdt, !volume, !help