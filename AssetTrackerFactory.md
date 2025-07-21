_AssetTrackerFactory_ is a contract that assists making [[AssetTracker]]s at scale. It is intended for use by broker/dealers or other token creators to make it servicing their entire token porfolio easier.

# Dependencies
* [[AssetTracker]]
* [[PermissionRegistry]]
* [ERC20 Pauseable](https://docs.openzeppelin.com/contracts/5.x/api/token/erc20#ERC20Pausable)
* [AccessControlDefaultAdminRules](https://docs.openzeppelin.com/contracts/5.x/api/access#AccessControlDefaultAdminRules)

# Public Members

```solidity
    bytes32 public constant FACTORY_ROLE
```
Required for control `isAssetRedeemer()`, `setAssetRedeemer()`, and `createZeroCouponBond()`

```solidity
      uint256 public oldestUnmaturedIndex;
```
A bookkeeping member to make searching the catalog of unmatured bonds less costly.

```solidity
      mapping(uint256 => address) public assets;
```
Mapping of CUSIP IDs to redeemable assets, CUSIP IDs are 1 based

```solidity
      mapping(address => uint256) public cusipIdByCouponAddress;
```
Mapping of addresses to parent CUSIP IDs

```solidity
      mapping(string => uint256) public cusipStringToId;
```
Mapping of CUSIP strings to CUSIP IDs to save space. The inverse can be read from the AssetToken.


```solidity
      uint256 public lastCusipId;
```
ID of the last added CUSIP, same as the total number of assets in the assets map.

```solidity
      PermissionRegistry public permissionRegistry;
```
Address of the permission register contract.

```solidity
    mapping(address => bool) public redeemers
```
List of redeemers and status.

# Public Functions

## Constructor
```solidity
  constructor(
    address _permissionRegistry
  ) AccessControlDefaultAdminRules(3 days, msg.sender)
```
`_permissionRegistry` is expected to be the address to a [[PermissionRegistry]] contract.


## getPermissionRegistry
```solidity
  function getPermissionRegistry() external view returns (address)
```
Get factory's PermissionRegistry.

## isAssetRedeemer
```solidity
    function isAssetRedeemer(
        address redeemer
    ) public view onlyRole(FACTORY_ROLE) returns (bool)
```
Check against registered redeemer contract list.

## setAssetRedeemer
```solidity
    function setAssetRedeemer(
        address redeemer,
        bool status
    ) public onlyRole(FACTORY_ROLE)
```
Add a asset redeemer or modify its status. Adds or overwrites an entry to the `redeemers` array.

## createZeroCouponBond
```solidity
    function createZeroCouponBond(
      string memory name,
      string memory symbol,
      string memory cusip,
      uint256 maturityTime,
      uint256 value
    ) public onlyRole(FACTORY_ROLE)
```
Creates a new zero coupon bond for use in the ecosystem. The `name`, `symbol`, `maturityTime`, and `value` variables are sent directly to the [[AssetTracker]] for use in its creation. `cusip` is used for checking internally to make sure the order is not a duplicate (e.g., the cusip already exists in the `AssetTrackerFactory`), and for adding to the Factory's internal tracking if it does. 

The `MINTER_ROLE`, `BURNER_ROLE`, and `PAUSE_ROLE` permissions for the [[AssetTracker]] are initially given to the owner of the `AssetTrackerFactory`. From there, that owner can authorize others as needed.

This function updates the `lastCusipId`, `cusipStringToId`, and `assets` members automatically. It further calls a private internal function to update `oldestUnmaturedIndex`. 

