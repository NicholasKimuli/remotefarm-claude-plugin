---
name: farm-setup
description: Add or change the things a RemoteFarm farm is built from. Use when the user wants to add a crop field, pasture or paddock, a planting season, a new crop planting, a new animal, a herd or flock, a beehive or several hives, or a new bee colony, or to rename or resize a crop field or pasture.
---

# Setting up the farm

## Look before you add

Call `get_farm_context` first. It lists the farm's crop fields, animal fields, planting seasons, crops, animals, animal types and their breeds, livestock groups, hives, colonies and hive types.

- If the thing the user names is already there, do not add it again. Use the change tools below, or ask what they meant.
- If a name could match two things, ask which one. Never guess an ID.

## Pick the right tool

| The user wants to add | Tool |
|-----------------------|------|
| Land where crops grow ("North Field") | `create_crop_field` |
| A pasture, paddock, pen or kraal | `create_animal_field` |
| A growing period ("Long rains 2027") | `create_planting_season` |
| A crop that was planted, or will be | `create_crop` |
| One animal with a name or tag ("a Friesian heifer called Lucy") | `create_animal` |
| A herd, flock or batch counted as one ("40 layers") | `create_livestock_group` (Pro) |
| One beehive | `create_bee_hive` (Pro) |
| Several hives of one type (2 to 50) | `create_bee_hives` (Pro) |
| A swarm caught or a package put into a hive | `create_bee_colony` (Pro) |

| The user wants to change | Tool |
|--------------------------|------|
| A crop field's name, size, unit, soil or notes, or the field it sits inside | `update_crop_field` |
| An animal field's name, size, unit or notes | `update_animal_field` |

If a tool refuses because of the plan, tell the user in one line which plan the feature needs and stop.

## Fill the fields from what the user said

- Fields: `size` and `unit` (acres, hectares or square_meters) only when the user gives them. If a new pasture has no name, name it from what the user said ("River Paddock") and say so. On a crop field, `parent_id` is the field it sits inside.
- `create_planting_season`: `start_date` is required. Leave out `end_date` if the user did not give one; RemoteFarm fills it.
- `create_crop`: `name` and `type` are required. Use `crop_field_id` and `planting_season_id` from the farm context. If the field does not exist yet, create it first with `create_crop_field`. For a crop not planted yet, send the future `planting_date`. Send `seed_unit` with `seed_quantity`.
- `create_animal`: `type_id` is required; take it from the animal types in the farm context. Pass the breed by name. A breed that matches none becomes a breed of this farm, and the reply says so; pass that on. RemoteFarm gives the tag number.
- `create_livestock_group`: send `head_count` when the user gives a number, and `type_ids` for the animal types in the group.
- `create_bee_hive` needs `hive_number` and `hive_type` by name ("Langstroth"). `create_bee_hives` takes `count` and `hive_type`, and `number_pattern` with one `{n}` only when the user wants their own numbering.
- `create_bee_colony` needs `bee_hive_id`. Leave out the breed and the name unless the user gave them; RemoteFarm fills them.
- Dates are ISO dates in the farm's time zone. Leave out a field the user did not give.

## Changes need a yes

`update_crop_field` and `update_animal_field` overwrite stored values. Say what will change and wait for a yes. No tool deletes a field, a crop or an animal; if the user asks to delete one, say so plainly.

## After saving

Reply in one or two lines with what was added and its record number. When you added several things, list them in one short line each.
