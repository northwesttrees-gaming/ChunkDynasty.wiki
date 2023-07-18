# Overview
Each world has its own claims folder which has files with all the created claims in the world.  
By default, there will be one claim made located at chunks x0 and z0 which will act as your spawn chunk.  
File names are named after the x and z axis point of the chunk. Example ``0_0.json``  

# Server Configuration
- ``chunk_x``: The minimum X position of the chunk.  
- ``chunk_z``: The minimum Z position of the chunk.  
- ``server_owned``: If the claim is server-owned.  
- ``active``: If the claim is active.  
- ``for_rent``: If the claim is for rent.  
- ``for_sale``: If the claim is for sale.  
- ``auto_payments``: If the claim can make auto payments from the owner's bank account.
- ``rent_price``: The amount of money to charge for renting the claim.
- ``sell_price``: The amount of money to charge for selling the claim.
- ``balance``: The amount of money in the claim.
- ``owner_name``: The current name of the owner of the claim.
- ``renter_name``: The current name of the player renting the claim.
- ``member_names``: A list of member names of the claim using commas to make new entries.
- ``clame_name``: The name of the claim.
- ``flags``: A list of flags for the claim using commas to make new entries.

*** 

### Chunk X
- The minimum X position of the chunk.
- Should not be edited.
- Entity Number NBT Variable.

### Chunk Z
- The minimum Z position of the chunk.
- Should not be edited.
- Entity Number NBT Variable.

### Server Owned
- Can be used to make server-owned claims that don't require payments.
- Entity Logic NBT Variable.

### Active
- If not server owned, and the claim has been paid the claim will remain active.
- Entity Logic NBT Variable.

### For Rent
- If true random players can join the claim for a price to have access to the claim.
- Only one player can rent at a time.
- Entity Logic NBT Variable.

### For Sale.
- If true you can gain money by selling the claim to another player. 
- This transfers ownership and resets permissions.
- Entity Logic NBT Variable.

### Auto Payments
- If true then the claim can send/take money from the owner's bank account directly.
- Entity Logic NBT Variable.

### Rent Price
- The price that is deducted from the renter each week.
- If the server is using ``use_rent_tax`` then the amount of money gained will be lower.
- Entity Number NBT Variable.

### Sell Price
- The total amount of money you want to sell the chunk for.
- If the server is using ``use_sale_tax`` then the amount of money gained will be lower.
- Entity Number NBT Variable.

### Balance
- If auto payments are disabled then the claim will use the claims balance.
- People renting will have their money added to the claim's balance if auto payments are disabled.
- If the claim is sold then the amount of money in the claim will be removed and sent to the old-owners bank account.
- If the server is using ``use_claim_cost`` and auto payments are disabled then the claim will deduct money from the balance of the claim instead.
- Entity Number NBT Variable.

### Owners Name
- This stores the display name of the owner.
- Entity String NBT Variable.

### Renter Name
- This stores the display name of the renter.
- Entity String NBT Variable.

### Member Names
- This stores the display name of all the members in the claim.
- Entity String NBT Variable.

### Claim Name
- This is the display name for the claim.
- The display name is used in the alert messages for the claim.
- Entity String NBT Variable.

### Flags
- This stores protection setting for the claim in a string array using commas to separate flags.
- Entity String NBT Variable.
- See this page for more information on flags  
  [[Wiki: Flags]](https://github.com/northwesttrees-gaming/ChunkDynasty/wiki/Claim-Flags)