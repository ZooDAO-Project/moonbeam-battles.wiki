#### ListingList is contract associated with list of eligible nft collections, royalte for these collections, and ve-model.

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

	