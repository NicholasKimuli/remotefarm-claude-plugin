---
name: beehive-records
description: Log beekeeping work in RemoteFarm. Use when the user reports a hive inspection, a honey harvest, a swarm, a queenless or absconded colony, a change in colony strength, a hive that needs repair or is out of use, a correction to a honey harvest, or asks about their hives, inspections or honey totals.
---

# Hive inspections, honey and colonies

Bee records need the Pro plan on the farm. If a tool refuses because of the plan, tell the user in one line and stop.

## Find the hive first

Call `get_farm_context` and match the hive the user names ("hive 3", "the top-bar by the gate") to a `bee_hive_id`, and a colony to a `bee_colony_id`. If two hives could match, ask which one. Never guess an ID.

## Pick the right tool

| The user says | Tool |
|---------------|------|
| They opened and checked a hive | `record_hive_inspection` |
| They took honey off | `record_honey_harvest` |
| A colony swarmed, absconded, died or was removed, or its queen or strength changed | `update_bee_colony` |
| A hive's number, type, status (active, inactive, needs_repair) or notes changed | `update_bee_hive` |
| A honey harvest was recorded wrong (amount, unit, date, honey type, hive) | `update_honey_harvest` |
| They want to check hives later | `create_task` (Pro) |

To add a new hive or a new colony, use the `farm-setup` skill.

An inspection that finds a problem is still an inspection. Record it with `record_hive_inspection` and put the finding in `notes`. If the finding changes the colony (no queen, colony gone), also offer `update_bee_colony`.

## Fill the fields from what the user said

- `record_hive_inspection`: set `queen_seen`, `temperament` (calm, nervous or defensive) and `brood_pattern` (good, patchy or none) only when the user said so. Leave out a field the user did not mention. Dates default to today; use the date the user gives ("yesterday", "on Saturday") as an ISO date in the farm's time zone.
- `record_honey_harvest`: `quantity` and `harvest_date` are required. Use the unit the user said (kg, lbs or litres). Send `bee_hive_id` only when the honey came from one known hive.
- `update_bee_colony`: an ended colony needs `end_reason` and `end_date`.
- `update_bee_hive` and `update_honey_harvest`: send only the values that change. `notes` replaces the notes already stored, so add the old notes to the new text if the user wants to keep them. `update_honey_harvest` needs the `honey_production_id`; find it with `search_records` `type` honey_production.

Changing a colony, a hive or a harvest overwrites what is stored. Before `update_bee_colony`, `update_bee_hive` or `update_honey_harvest`, tell the user what will change and wait for a yes.

## After saving

Reply with what was saved and the record number from the tool's reply, in one or two lines. If the tool says it changed or chose a value, pass that on.

## Questions about hives

- "When did I last inspect hive 2?" → `search_records` with `type` hive_inspections and `filters` `{"hive_id": <bee_hive_id>}` (this record type names the key `hive_id`).
- "How much honey this year?" → `search_records` with `type` honey_production and the date range, then add up the quantities by unit.
