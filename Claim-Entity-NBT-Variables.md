# Overview
NBT Variables are applied to the entity performing the action normally.  
When a global trigger takes place the claims.json file for that world will be read and stored to the entity.  
This allows other mods to make use of the variables stored in the entities as well as NorthGuard.

# Claim NBT Variables
### Added in 1.0.0
| Name | Type | Values | Example |
| --- | --- | --- | --- |
| NorthGuardClaimServerOwned | Boolean | true/false | true |
| NorthGuardClaimActive | Boolean | true/false | true |
| NorthGuardClaimForRent | Boolean | true/false | true |
| NorthGuardClaimForSale | Boolean | true/false | true |
| NorthGuardClaimPositionX | Number | Minimum X Chunk Coordinates | 16 |
| NorthGuardClaimPositionY | Number | Minimum Y Chunk Coordinates | 16 |
| NorthGuardClaimPositionZ | Number | Minimum Z Chunk Coordinates | 16 |
| NorthGuardClaimRentPrice | Number | Price | 0.0 |
| NorthGuardClaimSalePrice | Number | Price | 0.0 |
| NorthGuardClaimBalance | Number | Price | 0.0 |
| NorthGuardClaimOwner | Text | Owner's Name | NorthWestTrees |
| NorthGuardClaimRenter | Text | Renter's Name | NorthWestTrees |
| NorthGuardClaimName | Text | Claim Display Name | Hello World |
| NorthGuardClaimMember | Text | List Of Member's Names | NorthWestTrees,Bob, |
| NorthGuardClaimFlags | Text | List Of Flag Values | AA1,AB0, |