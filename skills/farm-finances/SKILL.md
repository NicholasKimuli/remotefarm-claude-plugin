---
name: farm-finances
description: Keep a farm's books in RemoteFarm. Use when the user reports a farm sale, purchase, payment or other income or expense, or asks how much the farm earned, spent or made, for a period or by category.
---

# Farm income and expenses

RemoteFarm records are entries in the farm's books. No tool makes a payment or moves money. If the user asks Claude to pay someone, say that you can't make payments and offer to record the expense instead.

## Record an entry

1. Call `get_farm_context` for the farm's `financial_categories` and currency.
2. Decide `type`: money in is INCOME, money out is EXPENSE.
3. Pick a `category_id` of the same type that fits ("Feed", "Veterinary", "Crop sales"). If none fits, ask whether to add one with `create_financial_category`, then use it.
4. Call `create_financial_record` with `type`, `amount`, `date` (ISO, farm time zone) and a short `description` in the user's words, such as "2 bags of maize to Mama Wanjiku".
5. The amount is stored in the farm's currency. If the user gives another currency, ask for the amount in the farm's currency rather than converting it yourself.
6. One entry per sale or purchase. For "bought feed for 3,000 and dewormer for 800", record two expenses.

Reply with the amount, type, category and record number in one line.

## Answer money questions

Use `finance_summary`:

- "This month" → leave the dates out.
- "Last month", "this year", "since March" → set `date_from` and `date_to`.
- "By category" or "what did we spend most on" → `by_category` true.
- "Month by month" or a trend → `by_month` true.

Lead with the answer: income, expense and net for the period, in the farm's currency. Add the top two or three categories when they help. Records with no category show as uncategorised.

To list individual entries, use `search_records` with `type` financial_records and the date range.
