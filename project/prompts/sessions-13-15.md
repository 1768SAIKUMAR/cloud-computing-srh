# AI use: Sessions 13 to 15, the board and the hand-in

Tool: Claude (chat), the same as in earlier sessions. I made every commit and push myself; Claude gave me drafts, explanations and commands.

## Report (docs/report.md)
- Prompt: "write my report from my own files" (ADRs, cost estimate, metrics, dashboard), and on 17 Dec, "check what changed in Shyam's repo" after the new report template.
- Used for: the first draft of the report, then the update to the new template: both diagrams, section 3 as three real problems (what I saw, how I found the cause, what I changed) and section 4 as a targets table.
- What I checked and changed: every number against my own files and bill (€48.88, 91%, 16-minute replay lag, 6 of 7 lanes, €22 for 25 shippers). Claude's first way of estimating a full production month (about €300, read from a chart) was wrong, because part of the bill fell in December; we redid it at list price for 730 hours (about €280), and I corrected it in six files.

## Board slides and practice
- Prompt: "create the board slides from my repo, matching Shyam's marking", then changes to the design, simpler speaker notes, and "score my voice notes slide by slide".
- Used for: the 13-slide deck, the speaker notes, and practice answers to likely questions (what Lambda means, Pub/Sub vs Kafka, how I got $1 per shipper, what happens at 100 shippers, what I'd do with an unlimited budget).
- What I changed: I removed animations I didn't want, asked for slides 8 and 9 to be four short points each so I could present them in my own words, and removed the backup slides. I presented the talk myself.

## CI (Session 10)
- Prompt: "check my repo against all the session tasks".
- What it found: my fork had no `.github/workflows/ci.yml`, a Session 10 core task. I added it myself on 15 Dec, gave my GitHub token the workflow permission, and checked that both jobs (Terraform and Python tests) passed.

## After the board
- Prompt: what Shyam asked me at the board: what happens if the number of shippers keeps growing, and which part of v2 I'd focus on.
- Used for: the "After the board" paragraph in the report and the section "If shippers keep growing" in docs/architecture/v2.md.
- What I checked: BigQuery's limit of 400 row-access policies per table, in Google's BigQuery quotas documentation.

**One prompt and what I did with it:** "If he asks how I got 1 dollar per shipper, where can I show it?" Claude pointed me to the 25-shipper table in docs/cost-estimate.md. I checked the sum myself (€22 ÷ 25 ≈ €0.90 ≈ $1) and kept that page open during the board.
