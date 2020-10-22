# Intro
Pythonmetaclass developed an exceptional useful tool : [All The Keeps](https://allthekeeps.com/deposits).

### The Idea
Provide insight into the workings of the Keep and tBTC systems - deposits, redemptions, who bonds for what, governance actions, etc. 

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
