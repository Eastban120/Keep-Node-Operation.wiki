**[Strategy for yETH Vault V2] Stake DAI in Barndbridge for BOND rewards, increase DAI holding**

**Summary**

Add a low risk, easy to implement strategy to stake DAI to receive [BOND](https://www.coingecko.com/en/coins/barnbridge) rewards from the new [Barnbridge Protocol](https://barnbridge.com/). BOND would be sold weekly for additional DAI which will be reinvested in staking.
BOND rewards are released weekly for a 25 week period, as of October 28 we are in the second week of this Liquidity Mining Program.

**Abstract**

This strategy can be used as for the yETH Vault, which mints DAI; it could also be used with a Vault that accepts DAI directly. 

[Barnbridge](https://barnbridge.gitbook.io/docs/) is a new protocol that aims to package tranches of different risk assets for faciliate access to investors based on a risk profile. They launched their Liquidity Mining Program on October 18, 2020. 800,000 of the 10 Million Total BOND's tokens will be used as rewards for StableCoins staking (DAI, USDC, sUSD). An additional 2 Million BOND will be used as rewards for the ETH-BOND pool.

<p align="center">
  <img width="450" src="https://user-images.githubusercontent.com/68167410/97356144-d5a42500-1865-11eb-817f-5ed937433679.png">
</p>

**Motivation**

This is a very simple strategy, which runs for a limited time, and could be very profitable for Yearn Users.
There is no apparent risk as the staking is in DAI. Currently there are about 340 Million staking in the [StableCoin Pools](https://app.barnbridge.com/pools). It is anticipated that the strategy will have diminishing returns as more BOND supply hits the market in the coming 25 weeks.

**Specification**

There would be a weekly action to harvest the BOND rewards, sell for DAI and stake those DAI back.

**For**
Implement the strategy.

**Against**
No action


