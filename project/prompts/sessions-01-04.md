# AI use: Sessions 1 to 4

Tool: Claude (chat). I used Claude throughout the course, sessions 1 to 12 and the hand-in. **In sessions 3 and 4, Claude made the commits and pull requests in my repo for me**; they are marked `Co-Authored-By: Claude` in the history (5b07f95, b9487ab, 5ddbac3, through pull requests #1 to #3, which I merged). From session 5 on, I typed and ran every command and made every commit myself.

My usual prompt: "explain step by step, theory first, then the commands", then pasting my terminal output or a screenshot so Claude could check it.

## Sessions 1 and 2: GCP fundamentals and storage
- Used for: understanding projects, regions, IAM and Terraform, and the Terraform changes (the schedules table, a lifecycle rule on the bucket, the state backend).
- What I did: ran terraform plan and apply in my own project (cc-saikumar), checked the row counts after loading, and kept terraform.tfvars and the state out of git.

## Session 3: batch, streams and architecture patterns
- Used for: drafts of docs/metrics.md, the architecture diagram and ADR 001 (Lambda with a thin, serverless speed layer), and delay_per_lane.sql for SHP06.
- What I did: ran the SQL in BigQuery myself; the lane results in metrics.md (6 of 7 lanes meet the target, SGSIN to BEANR at 50%) are from my own query. I chose the design for Coastline's focus on cost.

## Session 4: Docker and Kubernetes on GKE
- Used for: understanding containers, Deployments, replicas and rollouts.
- What I did: deployed the generator on my own GKE cluster; the kubectl output in docs/kubernetes.md (3 replicas, rollout history) is from my terminal.
