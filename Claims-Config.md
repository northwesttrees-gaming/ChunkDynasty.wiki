# Overview
Each world has its own ``claims.json``.  
Custom worlds are also supported with this modification.

# Server Configuration
- ``activated``: If true then the world will use NorthGuard for protection. The default is true.  
- ``use_my_economy``: If true player claims will use [MyEconomy](https://github.com/northwesttrees-gaming/MyEconomy) money in the claim block to keep the claim active.
- ``allow_auto_pay``: A setting for the world that can allow auto payment from the player's bank account using MyEconomy. (Planned)
- ``cost``: The price of the claim each week.
- ``property``: The main object for claims in the world.  
  - ``#``: Claim ID and the value is for its settings.  
    - ``Logic``: If the claim is a server-owned claim.  
    - ``Logic``: If the claim is active.  
    - ``Logic``: If the claim is for rent.
    - ``Logic``: If the claim is for sale.
    - ``Number``: The minimum X position of the chunk.
    - ``Number``: The minimum Y position of the chunk.
    - ``Number``: The minimum Z position of the chunk.
    - ``Number``: The claim rent price.
    - ``Number``: The claim sell price.
    - ``Number``: The claim balance.
    - ``String``: The owner's name of the claim.
    - ``String``: The renter's name of the claim.
    - ``String``: The claim's display name.
    - ``String``: A String array of member names.
    - ``String``: A String array of flags.

## Server Owned (Logic)
Server-owned can offer protection of server-owned land such as spawn without the need of adding money to the claim each week.

## Active (Logic)
This logic variable is ``true`` if the payment of that claim was carried through.  
This is normally automatically done if there is money in the claims balance but it can also be done through command to reactivate the claim.

## For Rent (Logic)
Players can rent out the claim, giving a member access to the claim through weekly payments, this is then added to the claims balance. If the value is ``true`` then players can rent this claim and make changes to it.

## For Sale (Logic)
Players can mark the claim for sale and set a price to sell the chunk to a new owner, if this value is ``true`` then another player can claim ownership.

## Chunk Pos X (Number)
This is the chunk's minimum position for the X coordinate.

## Chunk Pos Y (Number)
This is the chunk's minimum position for the Y coordinate. This is currently unused.

## Chunk Pos Z (Number)
This is the chunk's minimum position for the Z coordinate.

## Rent Price (Number)
This controls how much money the renter needs to pay each week.

## Sell Price (Number)
This controls how much money the claim is bought for by a third party.

## Balance (Number)
This is how much the claim has been stored in the account of the claim. The balance is used automatically when the claim's payment period is up if there is money in the claim. If the world config file supports players using their bank accounts from MyEconomy then it will make an attempt to use money from their after the claims balance. If this fails as well or it can't do so it will simply mark the claim as inactive which can be claimed by other players.

## Owner Name (String)
This is a single player's display name.
This stores the claim's current owner's name.  
This name can be set to "none" to disable ownership.
This is used when checking permissions. Owners always can do things in the claim.

## Renter Name (String)
This is a single player's display name.
This name is given to the renter of the claim.
This name can be set to "none" to disable renting names, this is done automatically if the renter leaves the claim.
This is used when checking permissions. Renters always can do things in the claim.

## Display Name (String)
When the "AM" flag is enabled owners, renters and members will get a message in chat letting them know about an event by someone not part of the claim.  
In the message, it will list the display name of what claim the action happened on.

## Member Names (String)
Example ``name1,name2,name3,``
This name is a string array, each name is separated by a comma.
This is a player's display name.
Member names can be added or removed by the owner or renter of the claim.
This name can be set to "none" to disable members, this is automatically done when the renter leaves or the claim is sold.
This is used when checking permissions. Members always can do things in the claim.

## Flags (String)
This is still early in planning but this gives owners access to control the protection of the claim using commands.
These are coded flags that are logic based to indicate specific claim protections.

For more information on flags read this page.  
[Wiki: Claim Flags](https://github.com/northwesttrees-gaming/NorthGuard/wiki/Claim-Flags)