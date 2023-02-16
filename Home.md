# ZooDAO 
## Nft battles arena

[Litepaper](https://zoodao.com/docs/ZooDAO-Litepaper.pdf)

#### This repository contains system of contracts associated with Nft battles of the ZooDAO project.

| contract | description |
| --- | --- |
| NftBattleArena| main battle system logics|
| NftStakingPosition| staking position nft minter and user functions|
| NftVotingPosition| voter position nft minter and user functions|
| BaseZooFunctions | external battles logics|
| ZooGovernance | connects battles with Functions|
| ListingList | ve-Model zoo contract. List of eligible projects for battles |
| xZoo | Contract for staking Zoo tokens for % of yield generated in battles. |
| Jackpot | Сontract for apply for a lottery for % of yield generated in battles. |

##### Dai from votes are staked for % in Yearn, and rewards for winners are generated from this income.

#### Mock folder.
| contract | description |
| --- | --- |
| DaiTokenMock| dai token fork with changed strings name and symbol |
| YearnMock | contract imitating yearn dai vault |
| ZooNftMock | simple nft contract used in tests |
| ZooTokenMock | simple erc20 token from brownie |
| ZooTokenMockMintable | erc20 OZ preset |
| TokenMock |
| ControllerMock |

#### testnet folder.
| contract | description |
| --- | --- |
| ZooNft| simple single mint erc721 contract. Used to deploy multiple times and random mint in faucet from different contracts.|
| ZooNftFaucet | outdated nft faucet contract, currently unused |
| ZooTokenFaucet | Actual faucet for testnet, contains function to mint random nft and give dai\zoo for testnet |


