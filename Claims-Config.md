# Overview
Each world has its own ``claims.json``.  
Custom worlds are also supported with this modification.

# Server Configuration
- ``activated``: If true then the world will use NorthGuard for protection. The default is true.  
- ``use_my_economy``: If true player claims will use [MyEconomy]() money in the claim block to keep the claim active.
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
    - ``String``: A String array of member names.
    - ``String``: A String array of flags. (Planned)
### Server Owned (Logic)
Server-owned can offer protection of server-owned land such as spawn without the need of adding money to the claim each week.

### Active (Logic)
This logic variable is ``true`` if the payment of that claim was carried through.  
This is normally automatically done if there is money in the claims balance but it can also be done through command to reactivate the claim.

### For Rent (Logic)
Players can rent out the claim, giving a member access to the claim through weekly payments, this is then added to the claims balance. If the value is ``true`` then players can rent this claim and make changes to it.

### For Sale (Logic)
Players can mark the claim for sale and set a price to sell the chunk to a new owner, if this value is ``true`` then another player can claim ownership.