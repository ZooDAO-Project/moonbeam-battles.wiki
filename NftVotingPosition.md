#### NftVotingPosition - contract for voter part interactions with the NftBattleArena.

When you vote for nft in battle arena, NftVotingPosition mints erc721 NFT with all information about your voting.


```
function createNewVotingPosition(uint256 stakingPositionId, uint256 amount) external
```
Vote for an NFT in arena and create your voting position.

```
function addDaiToPosition(uint256 votingPositionId, uint256 amount) external returns (uint256 votes)
```
Add additional dai/frax to your voting position.

```
function addZooToPosition(uint256 votingPositionId, uint256 amount) external returns (uint256 votes) 
```
Add additional zoo to your voting position.

```
function withdrawDaiFromVotingPosition(uint256 votingPositionId, address beneficiary, uint256 daiNumber) external onlyVotingOwner(votingPositionId)
```
Withdraw dai/frax from your voting position. If withdraw all, liquidates your position, so you need to create new one next time.

```
function withdrawZooFromVotingPosition(uint256 votingPositionId, uint256 zooNumber, address beneficiary) external onlyVotingOwner(votingPositionId)
```
Withdraw zoo from your voting position.

```
function claimRewardFromVoting(uint256 votingPositionId, address beneficiary) external onlyVotingOwner(votingPositionId) returns (uint256)
```
Claims reward from your voting position.

```
function swapVotesFromPosition(uint256 votingPositionId, uint256 daiNumber, uint256 newStakingPositionId, address beneficiary, uint256 newVotingPosition) external onlyVotingOwner(votingPositionId)
```
Swaps votes from one position to another. Liquidates old one, if withdraws all, creates new one, if no another voter position selected.

```
function batchClaimRewardsFromVotings(uint256[] calldata votingPositionIds, address beneficiary) external returns (uint256 reward)
```
Function to claim reward from miltiplie positions.

```
function batchWithdrawDaiFromVoting(uint256[] calldata votingPositionIds, address beneficiary, uint256 daiNumber) external
```
Function to withdraw dai/frax from miltiplie positions.

```
function batchWithdrawZooFromVoting(uint256[] calldata votingPositionIds, uint256 zooNumber, address beneficiary) external
```
Function to withdraw zoo from miltiplie positions.

```
function claimIncentiveVoterReward(uint256 votingPositionId, address beneficiary) external returns (uint256)
```
Functions to claim incentive reward for voter.

```
function batchClaimIncentiveVoterReward(uint256[] calldata votingPositionIds, address beneficiary) external returns (uint256 reward)
```
Function to claim incentive rewards from miltiplie positions.