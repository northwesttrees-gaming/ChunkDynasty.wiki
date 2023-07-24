# Overview
A list of tags that can bypass claims for mods can be found below.

### Flags
Tags have priority over flags so if there is a flag that does not allow say block right-click actions and you add plains to the biome then the tag will override the plains biome allowing blocks to be right-clicked.

### Namespace
The namespace is under ``chunkdynasty`` for all of these tags.

### Item Tags
- Players use the ``main-hand`` item for detection.  
- Entities use their ``slot 0`` item for detection if they have an inventory.  

### Biome Tags
- Biomes tags can allow other mods to disable protection types in specific biomes.

### Entity Tags
- Entities tags don't support players but do support most entities.
- Alt Entity tags are only for triggers that support source entity detection.
- Any tags with "_alt" allows you to bypass the alternate (source) entity.

### Block Tags
- Blocks can allow functions such as right-click events through NorthGuard.

# Bypass Tag List
### Added in 1.0.0
| Tag | Biome | Block | Entity | Item | Alt Entity Tag | Alt Entity |
| --- | --- | --- | --- | --- | --- | --- |
| bypass/before_entity_hurt | Yes | No | Yes | ??? | bypass/before_entity_hurt_alt | Yes |
| bypass/entity_attacked | Yes | No | Yes | ??? | bypass/entity_attacked_alt | Yes |
| bypass/right_click_entity | | | | | bypass/right_click_entity_alt | Yes |
| bypass/right_click_block | | | | | | No |
| bypass/left_click_block | | | | | | No |
| bypass/farmland_trampled | | | | | | No |
| bypass/block_placed | | | | | | No |
| bypass/bucket_filled | | | | | | No |
| bypass/pick_up_xp | | | | | | No |
| bypass/pick_up_item | | | | | | No |
| bypass/entity_griefing | | | | | | No |
| bypass/bonemeal_used | | | | | | No |
| bypass/struck_by_lightning | | | | | | No |
