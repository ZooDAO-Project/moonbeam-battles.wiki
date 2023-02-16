## XZoo is a contract for staking zoo for aditional rewards.


![eeeee](https://user-images.githubusercontent.com/99299061/219376002-62155933-d5d2-4569-82ef-d99167a4503e.jpg)

#### Users staking $ZOO tokens in the dApp can earn xZOO, entitling the user to a share of the yield generated in all NFT Battles
#### ZOO is generated for as long as ZOO tokens are staked in the dApp 
#### ZOO holders staking ZOO for their share of the xZOO pool secure 1.5% of the yield generated across all ongoing NFT Battles
 

```
/// @notice Function to set arena address.
function setNftBattleArena(address payable _nftBattleArena) external
```


```
/// @notice Function to stake zoo.
/// @return xZooPositionId - Id of position.
function stakeZoo(uint256 amount, address beneficiary) external returns (uint256 xZooPositionId)
```


```
/// @notice Function to claim reward from zoo staking.
function claimRewards(uint256 positionId, address beneficiary) external returns (uint256 amountOfstablecoins)
```

```	
/// @notice Function to return zoo to beneficiary used when staked.
function unlockZoo(uint256 positionId, address beneficiary) external returns (uint256 amountOfZoo)
```


```
/// @notice Function for both unlock and claim.
function unlockAndClaim(uint256 positionId, address beneficiary) external returns (uint256 amountOfZoo, uint256 rewardsForClaimer)
```


```	

/// @notice Function to add zoo to position.
function addZoo(uint256 positionId, uint256 amount) external
```



```
/// @notice Function to withdraw only part of staked zoo.
function withdrawZoo(uint256 positionId, uint256 amount, address beneficiary) external
```


```
function updateTotalStakedUpdated() public
```



```
/// @notice Function to get pending reward from staking zoo.
function getPendingReward(uint256 positionId) public view returns (uint256 yvTokens)
```


```
function getAmountByEpochAndPosition(uint256 epoch, ZooStakerPosition storage position) internal view returns (uint256 amount)
```