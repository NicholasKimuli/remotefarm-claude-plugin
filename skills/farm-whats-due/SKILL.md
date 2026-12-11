---
name: farm-whats-due
description: Give a farmer a short view of what needs doing on their RemoteFarm farm. Use when the user asks what is due, what is overdue, what to do today or this week, for a morning or weekly farm check, or which animals need vaccinating soon.
---

# What's due on the farm

Use the RemoteFarm connector's tools.

1. Call `list_farms`. If the user belongs to more than one farm and did not name one, ask which farm, or cover each farm in turn if they asked about "my farms".
2. Call `whats_due` with `days_ahead` set from the question: 1 for "today", 7 for "this week", 14 when no period is given, 30 for "this month". The tool allows at most 60.
3. Reply in this order, and leave out an empty section:
   - **Overdue:** tasks and vaccinations marked overdue, oldest first, with how many days late each one is.
   - **Coming up:** the rest, grouped by day, with the animal or field each item is for.
   - **Away:** workers on approved leave in the period.
4. Keep it short. One line per item. Use the farm's own names for animals, fields and workers.
5. If a section is in `skipped`, say in one line why it is missing (for example, tasks need the Pro plan). Do not guess at items you cannot see.
6. If a section says `truncated`, say that there are more items and offer to list them with `search_records`.
7. End with one offer that fits what you found, such as marking a task done (`update_task` with `status` completed) or recording a vaccination that was given. Do not change anything until the user says so.

## Examples

- "What's on for today?" → `whats_due` with `days_ahead` 1.
- "Which goats need shots this month?" → `whats_due` with `days_ahead` 30, then show only the vaccinations for goats.
