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
    