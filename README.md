# RemoteFarm for Claude

RemoteFarm is a farm management app for crops, livestock, bees, finances, tasks and workers. This plugin connects Claude to your RemoteFarm account and adds skills that teach Claude the everyday farm workflows: setting up fields, crops, livestock and hives, checking what is due, logging hive inspections and honey harvests, keeping livestock health, breeding and production records, recording income and expenses, logging crop work, and keeping worker leave.

## What you need

- A RemoteFarm account at [remotefarm.co](https://remotefarm.co). Sign-up is free.
- To save records, the farm needs a paid plan or a trial. On the Free plan Claude can read your records but not change them.
- Bees, livestock groups, tasks and worker leave need the Pro plan.

## Set it up

1. Add the RemoteFarm plugin from the Claude directory.
2. Open the plugin's **Connectors** tab and connect **RemoteFarm**.
3. Sign in to RemoteFarm when asked, and allow access.

Claude sees only the farms you belong to, and only what your role on each farm allows. To disconnect, remove RemoteFarm in Claude under **Customize** > **Connectors**. Deleting your RemoteFarm account also disconnects it.

## Use it

Talk to Claude the way you would talk to a farm manager. For example:

- "What is due on the farm this week?"
- "I inspected hive 3 today. The queen was there and the bees were calm."
- "We took 12 kg of honey off hive 2 this morning."
- "Bella the goat got her CDT booster today. The next one is due in six months."
- "Dewormed the whole layer flock with Piperazine."
- "Sold two bags of maize for 6,000 shillings yesterday."
- "How much did the farm earn and spend last month, by category?"
- "The beans on North Field started flowering."
- "Remind me to spray the tomatoes next Monday."
- "Add a new paddock by the river, about 2 hectares."
- "Daisy was served by the neighbour's bull on Monday."
- "We collected 14 litres of milk from Bella this morning."
- "John is off sick today."

The plugin has eight skills:

| Skill | What it does |
|-------|--------------|
| `farm-setup` | Adds crop fields, pastures, planting seasons, crops, livestock, herds and flocks, hives and colonies, and changes fields. |
| `farm-whats-due` | Gives a short daily or weekly view of overdue and upcoming tasks, vaccinations and worker leave. |
| `beehive-records` | Logs hive inspections and honey harvests, and changes colonies, hives and harvests. |
| `livestock-health` | Logs vaccinations, treatments and weights for single livestock and whole groups. |
| `livestock-records` | Logs breeding, births, deaths, feeding, moves and production, and keeps herd and flock counts. |
| `farm-finances` | Records income and expenses and answers money questions with totals. |
| `crop-records` | Logs growth stages, sprays and fertiliser, and harvests, sets up care plans and changes crops. |
| `farm-workers` | Adds and changes farm workers and logs their leave. |

## What the plugin can and cannot do

- The tools add and update farm records.
- One tool removes something: recording a livestock sale takes the sold livestock off the farm. Claude asks before it records a sale, and before it changes a record.
- No tool deletes a record.
- No tool makes a payment or moves money. A financial record is an entry in the farm's books only.

## Data

The plugin itself stores nothing and runs no code. It contains instructions (skills) and one connector entry. All farm data goes between Claude and your RemoteFarm account through the RemoteFarm MCP server at `https://remotefarm.co/mcp`, over HTTPS, after you sign in with OAuth. What you ask Claude to record is sent to RemoteFarm and saved on your farm. The plugin sends nothing to any other service.

RemoteFarm's privacy policy: <https://remotefarm.co/terms#privacy-policy>

## Help

- Guide: <https://remotefarm.co/docs/connect-ai>
- Support: <https://remotefarm.co/contact>

## License

MIT. See [LICENSE](LICENSE).
