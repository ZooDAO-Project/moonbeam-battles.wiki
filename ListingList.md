
#### ListingList is contract associated with list of eligible nft collections, royalte for these collections, and ve-model.


![33333](https://user-images.githubusercontent.com/99299061/219376311-c2d624bd-c5ea-47d7-8c3f-e85d4e18ae42.jpg)

```
function allowNewContractForStaking(address collection, address _royalteRecipient) external onlyOwner
```
* Function to allow new NFT contract into eligible collections.


```
function batchAllowNewContract(address[] calldata tokens, address[] calldata royalteRecipients) external onlyOwner
```
* Function to allow multiplie contracts into eligible projects.


```
function disallowContractFromStaking(address collection, address recipient) external onlyOwner
```
* Function to disallow contract from eligible projects and change royalte recipient for already staked nft.


```
function setRoyalteRecipient(address collection, address recipient) external onlyOwner
```
* Function to set or change royalte recipient without removing from eligible projects.


```
function voteForNftCollection(address collection, uint256 amount, uint256 lockTime) public
```
* Function to vote for nft collection in ve-model.


```
function unlockZoo(uint256 positionId) external
```
* Function too unlock zoo from ve-model.


```
function prolongate(uint256 positionId, uint256 lockTime) external
```
* Function to prolongate

	