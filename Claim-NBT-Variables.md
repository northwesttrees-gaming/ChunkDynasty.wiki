# Overview
NBT Variables are applied to the entity performing the action.  
Each claim has its own set of settings which can be found in the following path.  
``./<game_directory>/config/worlds/<world_name>/chunkdynasty/<world_path>/claims``  
The only variable not stored in the claim settings is ``ClaimStopEvent`` which is used to cancel the event.  
ClaimStopEvent is toggled based on the permissions from the claim's settings.

# Claim NBT Variables
### Added in 1.0.0
| Name | Type | Values | Example |
| --- | --- | --- | --- |
| ChunkDynastyClaimServerOwned | Boolean | true/false | true |
| ChunkDynastyClaimActive | Boolean | true/false | true |
| ChunkDynastyClaimForRent | Boolean | true/false | true |
| ChunkDynastyClaimForSale | Boolean | true/false | true |
| ChunkDynastyClaimAutoPayments | Boolean | true/false | true |
| ChunkDynastyClaimStopEvent | Logic | true/false | true |
| ChunkDynastyClaimPositionX | Number | Minimum X Chunk Coordinates | 16 |
| ChunkDynastyClaimPositionZ | Number | Minimum Y Chunk Coordinates | 16 |
| ChunkDynastyClaimRentPrice | Number | Price | 0.0 |
| ChunkDynastyClaimSellPrice | Number | Price | 0.0 |
| ChunkDynastyClaimBalance | Number | Price | 0.0 |
| ChunkDynastyClaimOwnerName | Text | Owner's Name | NorthWestTrees |
| ChunkDynastyClaimRenterName | Text | Renter's Name | NorthWestTrees |
| ChunkDynastyClaimMemberNames | Text | List Of Member's Names | NorthWestTrees,Bob, |
| ChunkDynastyClaimName | Text | Claim Display Name | Hello World |
| ChunkDynastyClaimFlags | Text | List Of Flag Values | AA1,AB0, |