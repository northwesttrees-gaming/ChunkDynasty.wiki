# Overview
A list of tags that can bypass claims for mods can be found below.

## Notes
- All tags are under the ``northguard`` namespace.
- Items for players are for the main-hand item.
- Items for entities are for slot 0 in their inventory.
- Biomes can disable NorthGuard in specific biomes.
- Entities don't support players but do support most entities.
- The tags with "_event" allows bypassing for event/target entities.
- Blocks can allow functions such as right-click events through NorthGaurd.

| Tag | Biome | Block | Entity | Item |
| --- | --- | --- | --- | --- |
| bypass/right_click_block | Yes | Yes | Yes | Yes |
| bypass/left_click_block | Yes | Yes | Yes | Yes |
| bypass/right_click_entity | Yes | No | Yes | Yes |
| bypass/right_click_entity_event | ^ | ^ | ^ | ^ |
| bypass/before_entity_hurt | Yes | No | Yes | Yes |
| bypass/before_entity_hurt_event | ^ | ^ | ^ | ^ |
| bypass/farmland_trampled | Yes | Yes | Yes | Yes |
| bypass/block_placed | Yes | Yes | Yes | Yes |
| bypass/bucket_filled | Yes | No | Yes | Yes |
| bypass/pick_up_xp | Yes | No | Yes | Yes |
| bypass/pick_up_item | Yes | No | Yes | Yes |
| bypass/entity_griefing | Yes | No | Yes | Yes |
| bypass/bonemeal_used | Yes | Yes | Yes | Yes |
| bypass/struck_by_lightning | Yes | No | Yes | Yes |