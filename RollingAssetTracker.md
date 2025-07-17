_RollingAssetTracker_ is a form of [[AssetTracker]] that is expected to give regular dividends. The stereotypical use case is something like a 10 year bond with a 6 month coupon. It can also be used to chain together fixed-term bonds so a bond automatically rolls into a new, like bond once it matures (for instance, a 3-month Treasury offering can roll into another 3-month Treasury offering).

# Dependencies
* [[AssetTracker]]

# Public Members
_RollingAssetTracker_ has all the public members of [[AssetTracker]].

```solidity
  uint256 public rollingIndex
  mapping(uint256=>Roll) public rolls;
```
These two members work together in order to identify how many dividends/coupons are associated with the _RollingAssetTracker_, and how many are left.

## Permission constants
These constants are used by the access control infrastructure to determine whether a message sender has permission to access sensitive functions. All roles are distinct from one another, and one role does not imply another. If a single user is expected to have multiple levels of access, the roles will need to be assigned individually. 

In addition to the roles implied by [[AssetTracker]], _RollingAssetTracker_ further has:

```solidity
bytes32 public constant ROLLER_ROLE
```
Required for `roll()`.

# Public Functions

## Constructor
```solidity
  constructor(
    string memory _name, 
    string memory _symbol,
    string memory _description,
    uint256 _maturityTime,
    address _factory
  ) AssetTracker(
      _name, 
      _symbol,
      _factory
    ) 
```
`_description` and `_maturitytime` are used to establish the `rolls` member.

`_factory` is expected to be of type _IAssetTrackerFactory_, of which [[AssetTrackerFactory]] is the most common implementation.

## mint, burn, pause, unpause, transferFrom
All of these functions are inherited from [[AssetTracker]], and are not overridden.

## rollAsset
```solidity
  function rollAsset(
    string memory description, 
    uint256 maturityTime,
    address[] memory burnAddresses,
    address[] memory mintAddresses,
    uint256[] memory mintValues
  ) public onlyRole(BURNER_ROLE) onlyRole(MINTER_ROLE) onlyRole(ROLLER_ROLE) 
```

Uses `maturityTime`, combined with the current block time, to determine how many entries of `rolls` to process.

`burnAddresses` is a list of addresses holding the _RollingAssetTracker_ that have decided to cash out the underlying asset, and thereby burn their tokens.

`mintAddresses` is a list of addresses holding the _RollingAssetTracker_ that have instead decided to use the proceeds to buy more of the underlying asset (or one like it). `mintValues` is used to determine how much of these newly rolled assets should be given to the associated `mintAddress`.

`mintAddresses` and `mintValues` must be of equal length and the position in their respective arrays determines how they will be paired. For example, `mintAddresses[0]` will receive the value at `mintValues[0]`, as `mintAddresses[7]` will receive the value at `mintAddresses[7]`. If the two arrays do not have equal length, an error will be generated and the call rejected.
