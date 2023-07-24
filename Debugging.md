> # ⚠ This page is being worked on!
Procedures can be debugged using the following strings while debug mode is set to ``true``.
# Debug Mode
When the debug mode variable is set to ``true`` you can then use debug strings to debug procedures.  
All outputs are printed to the console.

### Debug Strings
Debug strings are used to debug specific procedures this can be used in-game to test for conditions.  
All outputs are printed to the console.

### Debug Levels
Levels can be used to debug specific parts of the procedure.  
This can be done using ``(String).#`` for your debug string.  
Levels are optional, you can also just use debug strings for all levels.

# Protection Procedures
## AA - Block Right Clicked

## AB - Block Left Clicked

## AC - Entity Right Clicked

## AD - Before Entity Is Hurt
### CheckForClaimBeforeEntityIsHurt
- Calls: "GetWroldActiveState"
- Calls: "CheckForClaimBeforeEntityIsHurtCheckClaim"  

| | Value |
| --- | --- |
| String | check.for.claim.before.entity.is.hurt |
| Levels | 1 to 3 |

### CheckForClaimBeforeEntityIsHurtCheckClaim 
- Calls: "CheckClaimMembersSourceEntity" (Level 3a)
- Calls: "CheckClaimMembersSourceEntityOwner" (Level 3b)  

| | Value |
| --- | --- |
| String | check.for.claim.before.entity.is.hurt.check.claim |
| Levels | 1 to 3 |

## AE - Farmland Trampled

## AF - Block Placed

## AG - Bucket Filled

## AH - XP Picked Up

## AI - Item Picked Up

## AJ - Entity Griefed

## AK - Bonemeal Used

## AL - Struck By Lightning

## AP - Entity Attacked
### CheckForClaimEntityAttacked
- Calls: "GetWroldActiveState"
- Calls: "CheckForClaimEntityAttackedCheckClaim"  

| | Value |
| --- | --- |
| String | check.for.claim.entity.attacked |
| Levels | 1 to 3 |

### CheckForClaimEntityAttackedCheckClaim
- Calls: "CheckClaimMembersSourceEntity" (Level 3a)
- Calls: "CheckClaimMembersSourceEntityOwner" (Level 3b)  

| | Value |
| --- | --- |
| String | check.for.claim.entity.attacked.check.claim |
| Levels | 1 to 3 |