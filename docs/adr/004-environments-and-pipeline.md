# ADR 004: Dev and prod projects, every change through a pipeline

## Status
Accepted

Date: 2026-12-12

## Context
Five engineers join. Nobody may try changes on the platform shippers use, nothing in production may change by hand (Terraform included), and anyone on call must know what to do when an alert fires. Today the Terraform state is in files in my own Cloud Shell, and I run `terraform apply` myself.

## Options considered
1. **One project, separate datasets for dev and prod:** cheapest, but a mistake in dev can still delete prod resources, and IAM is harder to keep apart.
2. **Two projects, `dev` and `prod`, the same Terraform with different variables.** State in a versioned Cloud Storage bucket. GitHub Actions runs `terraform plan` on every pull request and `terraform apply` after merge, signing in with Workload Identity Federation (no key files).
3. **Three projects (`dev`, `staging`, `prod`):** a production-like test environment, but a third copy to pay for, which our small data doesn't need yet.

## Decision
We chose **Option 2**. The separation between projects is real (separate IAM and billing), and the Terraform is already written to take a `project_id`. Engineers get edit rights in `dev` only; in `prod` only the pipeline's service account can change resources. Branch protection on `main` requires a review and a green pipeline.

Every alert links to a section of `docs/runbook.md`: what it means, what to check first, and how to fix or escalate it. For example, the freshness alert (oldest unread message over 20 minutes) says to check the Pub/Sub subscription backlog, then the BigQuery subscription's errors.

## Consequences
- **Cost:** the dev project runs the same serverless parts with almost no data, a few euros a month; GitHub Actions is free for this repo.
- **Freshness:** no change.
- **Complexity:** two projects, a state bucket and a pipeline to maintain; Terraform state locking prevents two engineers applying at once.
- **What gets harder:** urgent fixes must still go through a pull request. An emergency path ("break glass" role, logged and reviewed afterwards) is in the runbook.
