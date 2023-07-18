# Overview
Claim flags are used to enable or disable events from happening for all players except for the owner, renter or its members.  
Flags use a string array to store what state the flag is in. To a general observer, it just looks like letters and numbers.  

## How Flags Work
``AA1,AB0,``

- Looking at the example above you can see two tags AA1 and AB0.  
- The ID of the tag is stored in the letters AA and AB.  
- The value of if the flag is enabled or disabled is in the number.  
- A value of 0 means it's disabled, while a value of 1 means it's enabled.

# List Of Flags
### Added in 1.0.0
- ``AA0/AA1`` - Controls "**BLOCK RIGHT-CLICK**" protection.
- ``AB0/AB1`` - Controls "**BLOCK LEFT-CLICK**" protection.
- ``AC0/AC1`` - Controls "**ENTITY RIGHT-CLICK**" protection.
- ``AD0/AD1`` - Controls "**ENTITY HURT**" protection.
- ``AE0/AE1`` - Controls "**FARMLAND TRAMPLE**" protection.
- ``AF0/AF1`` - Controls "**BLOCK PLACED**" protection.
- ``AG0/AG1`` - Controls "**BUCKET FILLED**" protection.
- ``AH0/AH1`` - Controls "**XP PICK UP**" protection.
- ``AI0/AI1`` - Controls "**ITEM PICK UP**" protection.
- ``AJ0/AJ1`` - Controls "**ENTITY GRIEFING**" protection.
- ``AK0/AK1`` - Controls "**BONEMEAL USED**" protection.
- ``AL0/AL1`` - Controls "**STRUCK BY LIGHTING**" protection.
- ``AM0/AM1`` - Controls "**ENTITY CHAT ALERTS**" messages.
- ``AN0/AN1`` - Controls "**PLAYER CHAT ALERTS**" messages.
- ``AO0/AO1`` - Controls "**PROJECTILE CHAT ALERTS**" messages.
- ``AP0/AP1`` - Controls "**ENTITY ATTACKED**" protection.