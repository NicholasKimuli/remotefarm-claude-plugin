---
name: livestock-records
description: Keep breeding, birth, feeding, movement and production records for livestock in RemoteFarm, and keep herd and flock counts right. Use when the user reports a mating or insemination, a birth, a pregnancy, a death, feed given, a move to another pasture, milk or eggs collected, or livestock bought, sold, born or lost in a herd or flock.
---

# Livestock records

For vaccinations, treatments and weights, use the `livestock-health` skill.

## One animal or a whole group?

Call `get_farm_context` first. It lists named animals (`animal_id`), livestock groups (`livestock_group_id`), animal fields and animal types.

- A named or tagged animal ("Bella", "cow 14") → an individual animal tool.
- A herd, flock or batch ("the broilers", "the goats") → a livestock group tool. Livestock groups need the Pro plan.
- If the name could be an animal or a group, or matches two animals, ask which one. Never guess an ID.

## Pick the right tool

| What happened | One animal | Whole group |
|---------------|-----------|-------------|
| Mated, served or inseminated | `record_animal_breeding` | not available; say so |
| Gave birth | `record_animal_birth` (the mother's `animal_id`) | `adjust_livestock_group_count` with `change_type` birth |
| Pregnant, sick, recovered, renamed | `update_animal` | not available; say so |
| Died | `update_animal` with `health_status` deceased and `died_on` | `adjust_livestock_group_count` with `change_type` death |
| Fed | `record_animal_feeding` | `record_livestock_group_treatment` with `treatment_type` feeding |
| Moved to another place | `record_animal_movement` | not available; say so |
| Milk, eggs, wool or another product collected | `record_animal_production` | not available; say so |
| Bought, sold, moved in or out, or a recount | `record_animal_sale` for a sale (see below) | `adjust_livestock_group_count` |
| Purpose or animal types of a group | | `update_livestock_group` |

## Fill the fields from what the user said

- `record_animal_breeding`: the female goes in `animal_id`. Send `breeding_partner_id` only when the male is on the farm; otherwise put "AI" or "neighbour's bull" in `sire`.
- `record_animal_birth`: RemoteFarm adds the newborn as a new animal. Send `gender` and `name` only when the user gave them.
- `record_animal_feeding`: `type`, `quantity` and `unit` are required. Buying feed is not a feeding record; offer to record the purchase as an expense with `create_financial_record`.
- `record_animal_movement`: `to_location` in the user's words. Send `animal_field_id` when the place is one of the farm's animal fields.
- `record_animal_production`: `product_type`, `quantity` and `date` are required. Selling the product is not a production record; offer `create_financial_record`.
- `adjust_livestock_group_count`: `quantity` is always a positive number; `change_type` gives the direction. Do not send a price. For money from a sale or paid for a purchase, offer `create_financial_record` as well.
- Dates are ISO dates in the farm's time zone ("last night" is yesterday). Leave out a field the user did not give.

## Changes need a yes

- `update_animal` and `update_livestock_group` overwrite stored values. Say what will change and wait for a yes. A death changes the animal's status for good, so confirm the animal first.
- `update_livestock_group` with `type_ids` replaces all of the group's types. Send every type the group should keep.
- `record_animal_sale` takes the animal off the farm. Confirm the animal and the details with the user first.
- No tool deletes an animal or a record. If the user asks to delete, say so plainly.

## After saving

Reply in one or two lines with what was saved and the record number. For a group count change, give the new head count if the tool returns it.

## Questions

- "What has Bella been fed this week?" → `search_records` with `type` animal_feeding, `filters` `{"animal_id": <id>}` and the date range.
- "How much milk did Daisy give this month?" → `search_records` with `type` animal_production and `filters` `{"animal_id": <id>}`, then total by unit.
- "How many broilers have we lost?" → `search_records` with `type` livestock_group_count_changes and `filters` `{"livestock_group_id": <id>, "change_type": "death"}`.
