---
name: farm-workers
description: Keep the farm's worker list and leave records in RemoteFarm. Use when the user hires or adds a farm hand, changes a worker's job title, phone or email, says a worker has left, or reports that a worker is off sick, on leave or away.
---

# Farm workers and leave

A farm worker is a person who works on the farm. It is not a farm member who signs in to RemoteFarm; to invite a member, the user does that in RemoteFarm under the farm's users.

## Find the worker first

Call `get_farm_context`. It lists active workers (`farm_worker_id`) and leave types (`leave_type_id`). A worker who has left is not in the farm context; find them with `search_records` `type` farm_workers and `filters` `{"is_active": false}`. If two workers share a name, ask which one. Never guess an ID.

## Pick the right tool

| The user says | Tool |
|---------------|------|
| A new person works on the farm | `create_farm_worker` |
| A worker's name, job title, phone or email changed | `update_farm_worker` |
| A worker no longer works on the farm | `update_farm_worker` with `is_active` false |
| A worker is off sick, on leave or away | `record_worker_leave` (Pro) |

If a tool refuses because of the plan, tell the user in one line that leave needs the Pro plan and stop.

## Fill the fields from what the user said

- `create_farm_worker`: `name` is required. Send `job_title`, `phone` and `email` only when the user gave them. A phone number has at most 20 characters.
- `record_worker_leave`: send `leave_type_id` only when the user names a type ("sick", "annual"); otherwise leave it out. RemoteFarm then picks Annual Leave and the reply says so; pass that on. For one day, leave out `end_date`. `end_date` is the last day off, not the day they return. Put the user's reason in `reason`.
- Dates are ISO dates in the farm's time zone.

## Changes need a yes

`update_farm_worker` overwrites stored values. Setting `is_active` false takes the worker out of the leave and task pickers. Say what will change and wait for a yes.

## After saving

Reply in one or two lines with what was saved and the record number.

## Questions

- "Who is off this week?" → use the `farm-whats-due` skill, or `search_records` with `type` worker_leave and the date range.
- "How many days has John taken off?" → `search_records` with `type` worker_leave and `filters` `{"farm_worker_id": <id>}`, then add up the days.
