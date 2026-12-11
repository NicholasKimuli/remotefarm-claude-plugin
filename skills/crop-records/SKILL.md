---
name: crop-records
description: Log crop work in RemoteFarm. Use when the user reports that a crop reached a growth stage, was sprayed or fertilised, or was harvested, wants a reminder or a care plan for crop work, wants to correct a crop's details, or asks about a crop's treatments, stages or yields.
---

# Crop records

## Find the crop first

Call `get_farm_context` and match the crop the user names ("the maize on North Field") to a `crop_id`. If two crops could match, for example maize on two fields, ask which one. Never guess an ID.

## Pick the right tool

| The user says | Tool |
|---------------|------|
| The crop is flowering, tasselling, podding, and so on | `record_crop_growth_stage` |
| They sprayed, fertilised or top-dressed it | `record_crop_treatment` |
| They harvested it | `log_crop_yield` |
| They want to do crop work later | `create_task` (Pro) |
| They want a care plan or schedule for the crop | `apply_crop_plan` (Pro) |
| A crop's name, variety, field, season, dates or seed were wrong, or it is finished or no longer grown | `update_crop` |

Work already done is a record. Work for later is a task. Buying the product is neither: offer to record the purchase as an expense with `create_financial_record`.

## Fill the fields from what the user said

- `record_crop_growth_stage`: put the stage in the user's words in `stage_name`.
- `record_crop_treatment`: `treatment_type` is fertilizer, pesticide (insecticides and fungicides too), herbicide or other. Put the product in `name`. Set `quantity` and `unit` only when the user gives them.
- `log_crop_yield`: set `yield_quantity` and the `unit` the user used (kg, tonne, bag and so on). `season_year` defaults to this year. Set `mark_harvested` true only when the user says the crop is finished.
- `create_task`: `due_date` is the day of the work. Set `remind_before` only when the user asks for a reminder.
- `apply_crop_plan`: send only `crop_id`. RemoteFarm picks the template and the start date and adds the plan's tasks. For one task or reminder, use `create_task` instead.
- `update_crop`: send only the values that change. `status` harvested with `actual_harvest_date` marks the crop finished; archived is for a crop that is no longer grown. To log how much was harvested, use `log_crop_yield`.
- Dates are ISO dates in the farm's time zone. Leave out a field the user did not give.

## Changes need a yes

`update_crop` overwrites stored values. Say what will change and wait for a yes. No tool deletes a crop; if the user asks to delete one, offer to archive it.

## After saving

Reply in one or two lines with what was saved and the record number.

## Questions

- "What have I sprayed on the tomatoes?" → `search_records` with `type` crop_treatments and `filters` `{"crop_id": <id>}`.
- "How much maize did we get?" → `search_records` with `type` crop_yields, then total by unit.
