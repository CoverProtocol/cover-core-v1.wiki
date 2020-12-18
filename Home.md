Welcome to the cover-core-v1 wiki! Check [Cover Protocol](https://coverprotocol.com) for product paper, user guides, and claims guides. 

Submit an issue if your question is not answered below. (DM [@crypto_pumpkin](https://twitter.com/crypto_pumpkin) may speed it up.)


# Tech FAQ
## How to calculate TVL for Cover Protocol?
To calculate the TVL, you need to get all the cover vaults addresses. Check the vaults' collateral balances, convert them to your preferred currency, and sum them up. Note: DAI and yDai(earn) are the only collaterals right now.
* From the factory, [get all protocol addresses](https://github.com/CoverProtocol/cover-core-v1/blob/main/contracts/interfaces/IProtocolFactory.sol#L13)
* From each protocol, [get all covers address](https://github.com/CoverProtocol/cover-core-v1/blob/main/contracts/interfaces/IProtocol.sol#L22)
* From each cover, [get the balance of the collateral](https://github.com/CoverProtocol/cover-core-v1/blob/main/contracts/interfaces/ICover.sol#L17)

Deployed factory addresses are in readme of this repo.
