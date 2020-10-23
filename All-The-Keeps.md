# Main Objective of Site and Documentation
**Site**: Provide insight into the workings of the Keep and tBTC systems - deposits, redemptions, who bonds for what, governance actions, etc. 

**Documentation**: how to use the information to support the most common workflows and functions associated with the Keep Network

# Intro
You can find details about most aspects related to the tBTC Network in this [Keep Network Document](https://estebank97.github.io/Keep-Node-Docs/#/).

This document describes how to use the information from [AllTheKeeps](https://allthekeeps.com) site the to support the most common workflows and functions associated with the tBTC Network for the main participants listed below.

The tBTC Network has three main participants:

**Random Beacon Node Operator**: to randomly create groups of Signers for New Keeps, which hold the Private Key that stores the supplied Bitcoin

**ECDSA Node Operator**: to sign Keeps and support the BTC -> tBTC Supply Peg with staked KEEP tokens and bonded ETH

**tBTC Network User (Minter/Redeemer)**: Moves Bitcoin <-> Ethereum


# Workflows supported by All The Keeps

**ECDSA Node Operator Management**

As an ECDSA Node Operator you need to understand and monitor your participation in the Network
* Keeps signed by your Operator
* Collateralization Ratio of each Deposit guaranteed by your Operator
* Redeem Deposit if below Liquidation Ratio

**Random Beacon Node Operator Management**

As a Random Beacon Operator you need to understand and monitor your participation in the Network
* Keeps signed by your Operator

**Deposits Tracking**

As a Depositor/Redeemer of TBTC in the Keep Network you need to understand:
* Status of your Deposit, both in the Bitcoin Chain as well as in the Ethereum Chain


# ECDSA Node Operator Management
Your Operator may be selected by the Random Beacon to participate as a signer in a Keep to hold a deposit of Bitcoin and mint TBTC.

To monitor Deposits signed by your Operator, go to the [Operators](https://allthekeeps.com/operators) page.
In this page you can see all the active Operators, with 

Here you access the same information as before, filtered for your Operator Address. It also includes 

The Deposit Status will be tracked in the [Deposits Page](https://allthekeeps.com/deposits)
A Deposit can have the following Statuses (**==> explain what each status means, timeouts**):

* Awaiting Withdrawal Signature
* Awaiting Funding Proof
* Awaiting Withdrawal Proof
* Funding Timeout
* Active
* Redeemed
* Liquidated
* Signer Setup Failed

By clicking on the Deposit contract link (==>pic of link) you get a detailed log (history) for each deposit


# Deposits

All TBTC that are minted on the [tBTC dApp](https://dapp.tbtc.network/deposit) are shown here.
By that a deposit contract is generated with the lot size specified.

<p align="center">
  <img width="450" src="https://user-images.githubusercontent.com/68087535/96767623-2671d480-13b3-11eb-803d-c71fb39686ba.png">
</p>


Each deposit has a state :

<p align="center">
  <img width="450" src="https://docs.keep.network/tbtc/img/generated/deposit-state-machine.png">
</p>




Each deposit contract has its own details page :

<p align="center">
  <img width="450" src="https://user-images.githubusercontent.com/68087535/96794203-2930f180-13d4-11eb-86b3-7bac67569ab2.png">
</p>


- Deposit created
- Signers have provided a Bitcoin address to receive the funds
- Bitcoin address provided
- Funded
- Redemption Requested
- Signers provided a redemption signature
- The signers provided a signature for the redemption Bitcoin transaction.
