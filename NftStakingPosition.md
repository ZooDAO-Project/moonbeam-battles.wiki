#### NftStakingPosition - contract for staker part interactions with the NftBattleArena.

When you stake an NFT in battle arena, NftStakingPosition mints its own erc721 NFT to represent your position.


```
function stakeNft(address token, uint256 id) external
```
* Function to stake Nft in battle arena, and get Nft-staker position.


```
function unstakeNft(uint256 stakingPositionId) external
```
* Function to unstake Nft from battle arena, and make Nft-staker position inactive.


```
function claimRewardFromStaking(uint256 stakingPositionId, address beneficiary) external
```
* Function to claim reward from staking position(i.e from staked Nft in arena).


```
function batchClaimRewardsFromStaking(uint256[] calldata stakingPositionIds, address beneficiary) external
```
* Function to claim rewards from multiple staking positions


```
function batchUnstakeNft(uint256[] calldata stakingPositionIds) external
```
* Function to unstake multiplie nfts.

```
function claimIncentiveStakerReward(uint256 stakingPositionId, address beneficiary) external returns (uint256)
```
* Function to claim incentive reward for staker.

```
Function batchClaimIncentiveStakerReward(uint256[] calldata stakingPositionIds, address beneficiary) external returns (uint256 reward)
```
* Function to claim multiplie incentive rewards from different positions.