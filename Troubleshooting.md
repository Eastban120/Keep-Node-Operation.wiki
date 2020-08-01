## Introduction
First of all: make sure that you are running the latest versions of clients with the latest contracts. Having connected peers + infura queries is the key to success.

You can check the logs for each node with these commands :
`docker logs *node-name*`

You can find your nodes name with the `docker ps` command (last column -> names)

If you see connected peers you should be fine:

graf 1

In this example are [27] connected peers.

If you have connected peers then your node is up and running.

On the other side, if you see CRITICAL or some WARNING messages, then maybe your node is not working properly.
Let’s see some common examples and point in the right direction to solve them :

## Just ignore these WARNINGS:


Connection to some specific peer couldn’t be established, shouldn’t be a problem….as you can see you’re connected 71 peers, so it’s ok !

## Config.toml File errors:

Check your.toml file on your node’s folder, some sort of grammar error, something misspelled.


Check that you set the password correctly, as in :
export KEEP_CLIENT_ETHEREUM_PASSWORD="your_eth_wallet_password"



This shows contracts which are defined in the Config.toml file. Make sure you’ve got the latest updates. (You can double check on the pinned messages in the discord channel or in Github (https://github.com/keep-network/keep-ecdsa/blob/master/docs/run-keep-ecdsa.adoc)

When updating addresses inside Config.toml 
From time to time performing some updates on the node is necessary, e.g. when Keep Team updates Contract addresses :
 
In this example the addresses where changed at the wrong spot inside Config.toml.


## Token Delegation / Contracts authorization

Self explanatory, you have to go to the Keep Token app, and check if token delegation or contracts authorization is missing.

## Other

Some sort of problem with Keep Contracts on-chain, nothing you can do about it.



 Problem is on-chain, something to do with trying to join the bonded sortition pool.
