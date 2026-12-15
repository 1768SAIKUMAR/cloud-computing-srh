# AI use: Sessions 8 to 12, and the hand-in

Tool: Claude (chat). In these sessions I typed and ran every command myself and made my own commits and pushes; Claude only gave me explanations, text and commands. (In sessions 3 and 4 Claude made some commits for me, see sessions-01-04.md.)

## Session 8: Spark on Dataproc
- Prompt: "explain step by step, theory first", help with the Spark job and the Kafka replay, and a draft of docs/lambda-vs-kappa.md.
- Used for: understanding the Lambda (Spark batch) and Kappa (replay) runs, reading Spark's physical plan (shuffles, broadcast join), and the comparison table.
- What I changed: I ran both jobs myself. The figures are from my own runs: Spark 2 min 11 s on 117,358 archived messages, the Dataflow replay 1 h 46 min with 368,109 rows written, and the same on-time share on 26 Nov (KST 0.585, HRZ 1.000).

## Session 9: Databricks
- Prompt: "fill in the TODOs in the starter notebook" (after editing cells by hand went wrong), then a draft of docs/week-3.md.
- Used for: the silver-table filter and de-duplication (`TRY_CAST`, `QUALIFY ROW_NUMBER()`), the gold on-time-share query, and the "with carrier" model features.
- What I did and changed: imported and ran the notebook myself in Databricks (Run all, no errors) and exported it. I checked the export was my real run (`grep` for my own results: 0.734 accuracy with carrier, 22,549 rows after the overwrite). The numbers in week-3.md are from my own run: 117,358 events in bronze and silver, gold matching the batch table on 26 Nov.

## Session 10: Production readiness
- Prompt: "explain step by step how to set up the alert and the budget, theory first", and "what should the alert threshold be for a 30-minute target?"
- Used for: choosing the alert at 20 minutes (10 minutes before Coastline's 30-minute target), the README section on freshness, and reading my Billing report into docs/cost-estimate.md.
- What I did and changed: filled in my own terraform.tfvars and ran terraform apply. The figures are from my own bill (€48.88, GKE €34.22). Claude's check of what was still running found my GKE cluster `freight` still up, and I deleted it. After the course update on 12 Dec I raised the budget from 25 to 50 (€50 ≈ $60).

## Sessions 11 and 12: Evolution brief and redesign
- Prompt: "read the evolution brief and my v1 design and ADR 001, and draft the impact table, v2 diagram, ADRs, migration plan and cost at 25 shippers for Coastline".
- Used for: first drafts of docs/redesign/impact.md, docs/architecture/v2.md, ADRs 002–006, docs/redesign/migration-plan.md and the 25-shipper section of docs/cost-estimate.md.
- What I changed: updated every budget figure after the course update (launch $60, redesign $30 per shipper, $750 in total), and decided not to add anything back with the higher budget, because none of Coastline's targets needs it.

## Checking my repo before the hand-in (13 Dec)
- Prompt: "check my fork for mistakes", then drafts of ADR 007, docs/what-if.md, docs/runbook.md and the new README.
- What it found and I fixed: **a wrong fact in docs/dataflow.md** (drafted with Claude in session 7): it said Coastline "only ships by air", but Coastline ships by ocean and air, and it claimed Coastline had said 15-minute-old data "is fine", which Coastline never said. I corrected both. Also: notes that the budget changed in the v1 diagram and ADR 001, and two Terraform lock files I had committed by mistake.
- Lesson: AI drafts can state things that sound right but aren't in the brief. I check every fact about Coastline against `project/shippers.md` and every number against my own output.

## What I can explain
Why Pub/Sub instead of Kafka for Coastline (the cluster was 91% of my bill), why the alert is at 20 minutes, why shared tables with `shipper_id` and row-level access instead of a dataset per shipper, why the API reads snapshots instead of querying BigQuery, why a benchmark needs at least 5 shippers on a lane, and why scaling GKE to zero nodes still costs money.
