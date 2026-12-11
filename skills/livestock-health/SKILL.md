---
name: livestock-health
description: Keep livestock health and growth records in RemoteFarm. Use when the user reports a vaccination, deworming, medicine, vet visit, illness, injury, dip or weight for an animal or a whole herd or flock, or asks about an animal's health history or next vaccination.
---

# Livestock health records

## One animal or a whole group?

Call `get_farm_context` first. It lists named animals (`animal_id`) and livestock groups (`livestock_group_id`).

- A named or tagged animal ("Bella", "cow 14") → an individual animal tool.
- A herd, flock or batch ("the layers", "all the broilers") → `record_livestock_group_treatment`. Livestock groups need the Pro plan.
- If the name could be an animal or a group, or matches two animals, ask which one. Never guess an ID.

## Pick the right tool

| What happened | One animal | Whole group |
|---------------|-----------|-------------|
| Vaccine | `record_animal_vaccination` | `record_livestock_group_treatment` with `treatment_type` vaccination |
| Deworming, medicine, illness, injury, vet visit | `record_animal_medical` | `record_livestock_group_treatment` with `treatment_type` deworming or medical |
| Weighed | `record_animal_weight` | not available for groups; say so |

The cost of a vaccine, drug or vet visit is not part of a health record. If the user mentions a price, offer to record it as an expense with `create_financial_record`.

## Fill the fields from what the user said

- Use the farm's date for "today" and turn "yesterday" or a weekday into an ISO date in the farm's time zone.
- `record_animal_vaccination`: set `next_vaccination_date` when the user gives one ("booster in six months" → the date six months on). It drives the reminders in `whats_due`.
- `record_animal_medical`: `condition` is what the animal was treated for. Put the medicine in `medication` and what was done in `treatment`. Set `follow_up_date` when the user gives one.
- Leave out any field the user did not give. Do not invent a dosage.

## Sales and changes need a yes

- `record_animal_sale` takes the animal off the farm. Only use it for a real sale, and confirm the animal and the details with the user first.
- Any `update_` tool overwrites stored values. Say what will change and wait for a yes.
- No tool deletes an animal or a record. If the user asks to delete, say so plainly.

## After saving

Reply in one or two lines with what was saved and the record number. If the tool says it chose a value (for example a default), pass that on.

## Questions

- "Show Bella's vaccinations" → `search_records` with `type` animal_vaccination and `filters` `{"animal_id": <id>}`.
- "Which animals are due shots?" → use the `farm-whats-due` skill.
- "How has Bella's weight changed?" → `search_records` with `type` animal_weight, then describe the trend.
