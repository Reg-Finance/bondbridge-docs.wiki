_AssetTracker_ is the most basic building block in the BondBridge system. It represents a specific Asset you want to track, usually an individual bond issuance. 

# Dependencies
* [ERC20Pausable](https://docs.openzeppelin.com/contracts/5.x/api/token/erc20#ERC20Pausable)
* [AccessControlDefaultAdminRules](https://docs.openzeppelin.com/contracts/5.x/api/access#AccessControlDefaultAdminRules)
* [[PermissionRegistry]]

# Public Members

```solidity
IAssetTrackerFactory public factory
```

The [[AssetTrackerFactory]] that spawned this particular AssetTracker. It is useful in auditing what precisely came from where, but is also used to access the [[PermissionRegistry]] that this AssetTracker references for updates.

## Permission constants
These constants are used by the access control infrastructure to determine whether a message sender has permission to access sensitive functions. All roles are distinct from one another, and one role does not imply another. If a single user is expected to have multiple levels of access, the roles will need to be assigned individually. 

```solidity
bytes32 public constant MINTER_ROLE
```
Required for `mint()`.

```solidity
bytes32 public constant TRANSFER_ROLE
```
Required for `transferFrom()`

```solidity
bytes32 public constant BURNER_ROLE
```
Required for `burn()`

```solidity
bytes32 public constant PAUSE_ROLE
```
Required for `pause()` and `unpause()`

# Public Functions

## Constructor
```solidity
    constructor(
      string memory _name, 
      string memory _symbol,
      address _factory
    )
```
`_factory` is expected to be of type _IAssetTrackerFactory_, of which [[AssetTrackerFactory]] is the most common implementation.

## Mint
```solidity
    function mint(address to, uint256 amount) public onlyRole(MINTER_ROLE) returns (bool) 
```
As per [OpenZeppelin's ERC20 Mint](https://docs.openzeppelin.com/contracts/5.x/api/token/erc20#ERC20-_mint-address-uint256-). Requires that the caller has the MINTER_ROLE permission.

## Burn
```solidity
    function burn(address from, uint256 amount) public onlyRole(BURNER_ROLE) returns (bool) 
```
As per [OpenZeppelin's ERC20 Burn](https://docs.openzeppelin.com/contracts/5.x/api/token/erc20#ERC20-_burn-address-uint256-). Requires that the caller has the BURNER_ROLE permission.

## Pause
```solidity
    function pause() public onlyRole(PAUSE_ROLE) 
```
As per [OpenZeppelin's ERC20Pauseable's pause](https://docs.openzeppelin.com/contracts/5.x/api/utils#Pausable-_pause--), providing a public seam to this otherwise private functionality. Requires that the caller has the PAUSE_ROLE permission.

## Unpause
```solidity
    function unpause() public onlyRole(PAUSE_ROLE) 
```
As per [OpenZeppelin's ERC20Pauseable's unpause](https://docs.openzeppelin.com/contracts/5.x/api/utils#Pausable-_unpause--), providing a public seam to this otherwise private functionality. Requires that the caller has the PAUSE_ROLE permission.

## TransferFrom
```solidity
    function transferFrom(address from, address to, uint256 value) public override(ERC20) returns (bool) {
```
Checks to ensure that the message sender has the TRANSFER_ROLE permission. If so, calls [transfer](https://docs.openzeppelin.com/contracts/5.x/api/token/erc20#IERC20-transfer-address-uint256-) as per the normal ERC20 spec. Otherwise, it attempts to call [spendAllowance](https://docs.openzeppelin.com/contracts/5.x/api/token/erc20#ERC20-_spendAllowance-address-address-uint256-), with the associated errors if an allowance is not available.

# Private functions

## _Update
```solidity
    function _update(address from, address to, uint256 value) internal override(ERC20Pausable)
```
Overrides to check if both `from` and `to` have a known presence in the [PermissionRegistry] that the AssetTracker refers to. Both are required to be permissioned; if not, _update will return an error and whatever change was pending will be halted. If both addresses are permissioned, it calls [[_update]](https://docs.openzeppelin.com/contracts/5.x/api/token/erc20#ERC20-_update-address-address-uint256-) as normal.

Permissions are not checked if `address(0)` is passed in, so mints and burns are not impeded.