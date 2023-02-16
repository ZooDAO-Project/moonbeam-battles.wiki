Jackpot is a contract for both jackpots for staker and voter.

![2222](https://user-images.githubusercontent.com/99299061/219374883-02a19a8b-0eb3-466b-b4a8-7dd860eea931.jpg)

`function chooseWinner(uint256 epoch) external`

Function to choose jackpot winner in selected epoch.

`function stake(uint256 id, address beneficiary) external returns (uint256)`

Function to stake Nft position to take part in jackpot.

`function unstake(uint256 id, address beneficiary) external`

Function to unstake Nft position.


`function checkReward(uint256 id, uint256 epoch) public view returns (uint256 yvTokensReward)`

Function to check if selected position have reward or not in selected epoch. 

`function claimReward(uint256 id, uint256 epoch, address beneficiary) external returns (uint256 rewards)`

Function to claim reward from jackpot

