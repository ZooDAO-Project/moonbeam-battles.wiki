
##### NftBattleArena is time-based cyclic contracts with five stages in each season.
##### NftBattleArena contract represents core arena logics, like stages, staking, voting, pairing and choosing winner.


![1123123](https://user-images.githubusercontent.com/99299061/219376532-1e7adc4c-7eb1-47ce-8b2d-04502d3f4f01.jpg)

1. **`1st stage: Staking and unstaking of nfts, claiming rewards from previous seasons, withdrawing dai/frax and zoo.`**
2. **`2nd stage: Voting for nft with dai/frax, adding additional dai/frax, recomputeDaiVotes.`**
3. **`3rd stage: Pairing of nft for battle.`**
4. **`4th stage: Boosting\voting for nft with Zoo, adding more zoo, recomputeZooVotes.`**
5. **`5th stage: Random request and Choosing winners in pair.`**

```
function createStakerPosition(address staker, address token) public only(nftStakingPosition) returns (uint256)
```
Creates staker position. Called from contract NftStakingPosition. Requires 1st stage.

```
function removeStakerPosition(uint256 stakingPositionId, address staker) external only(nftStakingPosition)
```
Removes Nft from arena and makes staker position inactive. Staking again will create new position. Requires 1st stage.

```
function createVotingPosition(uint256 stakingPositionId, address voter, uint256 amount) external only(nftVotingPosition) returns (uint256 votes, uint256 votingPositionId)
```
Creates voting position.Called from contract NftVotingPosition. Requires stage 2.

```
function recomputeDaiVotes(uint256 votingPositionId) public
```
Function to recompute dai/frax votes if previously voted with low multiplier. Requires stage 2.

```
function recomputeZooVotes(uint256 votingPositionId) public
```
Function to recompute zoo votes if previously voted with low multiplier. Requires stage 4.

```
function addDaiToVoting(uint256 votingPositionId, address voter, uint256 amount, uint256 _yTokens) public only(nftVotingPosition) returns (uint256 votes)
```
Function to add aditional dai/frax to your voting position. Requires stage 2.

```
function addZooToVoting(uint256 votingPositionId, address voter, uint256 amount) external only(nftVotingPosition) returns (uint256 votes)
```
Function to add aditional zoo to your voting position. Requires stage 4.

```
function withdrawDaiFromVoting(uint256 votingPositionId, address voter, address beneficiary, uint256 daiNumber, bool toSwap) public only(nftVotingPosition)
```
Function to withdraw dai/frax from voter position. Requires stage 1.

```
function _liquidateVotingPosition(uint256 votingPositionId, address voter, address beneficiary, uint256 stakingPositionId, bool toSwap) internal
```
Internal function, called when withdraws all dai/frax from voting position, making it inactive(forever).

```
function withdrawZooFromVoting(uint256 votingPositionId, address voter, uint256 zooNumber, address beneficiary) external only(nftVotingPosition)
```
Function to withdraw zoo from voting position. Requires stage 1.


```
function claimRewardFromVoting(uint256 votingPositionId, address voter, address beneficiary) external only(nftVotingPosition) returns (uint256 daiReward)
```
Function to claim reward from voting position. Requires stage 1.


```
function getPendingVoterReward(uint256 votingPositionId) public view returns (uint256 yTokens, uint256 wells, uint256 glmrs)
```
Function to see pending voter rewards.


```
function claimRewardFromStaking(uint256 stakingPositionId, address staker, address beneficiary) public only(nftStakingPosition) returns (uint256 daiReward)
```
Function to claim staking rewards. Requires stage 1.


```
function getPendingStakerReward(uint256 stakingPositionId) public view returns (uint256 stakerReward, uint256 end)
```
Function to see pending staker rewards.


```
function pairNft(uint256 stakingPositionId) external
```
Function to pair nft for battles. Chooses random non-zero voted nft from contract for an opponent. Requires stage 3.


```
function chooseWinnerInPair(uint256 pairIndex) external
```
Function to choose who is winner in pair. If its the last pair, immidiately end season. Requires stage 5. 


```
Function to increment epoch. function updateEpoch() public {
```
Function to start new season. Called from chooseWinner or manually if time for season already ended. Requires stage 5.


```
function calculateIncentiveRewardForVoter(uint256 votingPositionId) external only(nftVotingPosition) returns (uint256 reward)
```
Function to calculate incentive reward from ve-Zoo for voter. 


```
function calculateIncentiveRewardForStaker(uint256 stakingPositionId) external only(nftStakingPosition) returns (uint256 reward)
```
Function to calculate incentive reward from ve-Zoo for staker. 


```
function getCurrentStage() public view returns (Stage)
```
Function to view current stage in battle epoch. 