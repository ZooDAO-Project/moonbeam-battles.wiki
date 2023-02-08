#### BaseZooFunctions is a contract for some core arena features, which are able to be changed in future.
#### At this moment, this contract mostly associated with random generation and last minute sniping guard(vote multiplier).

```
function resetRandom() external onlyArena
```
* Function to reset random number from battles.


```
Function fulfillRandomness(bytes32 requestId, uint256 randomness) internal override 
```
* Function to fullfill random from VRF


```
Function requestRandomNumber() external onlyArena
```
* Function to request random from chainlink or blockhash to arena.


```
function computePseudoRandom() external view returns (uint256)
```
* Function generates pseudo random number from blockhash.


```
function getRandomResultByEpoch(uint256 epoch) external view returns (uint256)
```
* Returns random result for chosen season.


```
function getRandomResult() external view returns(uint256) {
```
* Function to get random number.
	
```
function decideWins(uint256 votesForA, uint256 votesForB, uint256 random) external pure returns (bool)
```
* Function decides who is the winner from battle, according to random number and votes on each side.


```
function computeVotesByDai(uint256 amount) external view returns (uint256 votes)
```
* Function to compute amount of votes from dai/frax, by using different multiplier depending on time till the end of the stage. Last minute sniping guard.


```
function computeVotesByZoo(uint256 amount) external view returns (uint256 votes)
```
* Function to compute amount of votes from zoo, by using different multiplier depending on time till the end of the stage. Last minute sniping guard.


```
function setStageDuration(Stage stage, uint256 duration) external onlyOwner
```
* Function to change duration of stages.
