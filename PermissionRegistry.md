_PermissionRegistry_ is an implementation of a soulbound NFT that the BondBridge ecosystem uses to control the dissemination of [[AssetTracker]] tokens.

Each [[AssetTracker]] token regards exactly one implementation of _PermissionRegistry_ as valid. This allows for multiple people to make entirely separate walled ecosystems.

# Dependencies
* [IERC721](https://docs.openzeppelin.com/contracts/5.x/erc721)
* [ERC721URIStorage](https://docs.openzeppelin.com/contracts/5.x/api/token/erc721#ERC721URIStorage)
* [AccessControlDefaultAdminRules](https://docs.openzeppelin.com/contracts/5.x/api/access#AccessControlDefaultAdminRules)

# Public Members

## Permission constants
These constants are used by the access control infrastructure to determine whether a message sender has permission to access sensitive functions. All roles are distinct from one another, and one role does not imply another. If a single user is expected to have multiple levels of access, the roles will need to be assigned individually. 

```solidity
bytes32 public constant MINTER_ROLE
```
Required for `mint()`.

```solidity
bytes32 public constant BURNER_ROLE
```
Required for `burn()`

# Public Functions

## Constructor
```solidity
    constructor()
```
Implicitly calls the `ERC721()` constructor and the `AccessControlDefaultAdminRules()` constructors.

## mint
```solidity
    function mint(address to, string memory tokenURI) public onlyRole(MINTER_ROLE) returns (bool) 
```
Calls [OpenZeppelin's ERC721 _safeMint](https://docs.openzeppelin.com/contracts/5.x/api/token/erc721#ERC721-_safeMint-address-uint256-), then immediately calls [_setTokenURI](https://docs.openzeppelin.com/contracts/5.x/api/token/erc721#ERC721URIStorage-_setTokenURI-uint256-string-). Requires that the caller has the MINTER_ROLE permission.

## burn
```solidity
    function burn(address from) public onlyRole(BURNER_ROLE) returns (bool) 
```
As per [OpenZeppelin's ERC721 Burn](https://docs.openzeppelin.com/contracts/5.x/api/token/erc721#ERC721-_burn-uint256-). Requires that the caller has the BURNER_ROLE permission.

## supportsInterface
```
function supportsInterface(bytes4 interfaceId) public view override(ERC721URIStorage, AccessControlDefaultAdminRules) returns (bool)
```
As per [OpenZeppelen's ERC721 supportsInterface](https://docs.openzeppelin.com/contracts/5.x/api/token/erc721#ERC721URIStorage-supportsInterface-bytes4-). 

## approve and approveForAll
These functions are unsupported.


# Private functions

## _Update
```solidity
    function _update(address to, uint256 value, address auth) internal override(ERC721)
```
Overrides initiated transfers to anywhere but the (0) burn address, enforcing the soulbound semantics.