# Veritas Catholica Scripturae operating instructions

## Start each task

- GitHub cftrevizo/Veritas-Catholica-Scripturae main is authoritative for accepted work. Inspect branch, HEAD, working changes and available remote revision. Identify local drafts and stale snapshots. Preserve existing edits. Keep other repositories and ChatGPT suggestions separate until approved and integrated.
- Read [sync](docs/CHATGPT_SYNC.md), [status](docs/PROJECT_STATUS.md), [incoming plan](docs/IMPLEMENTATION_PLAN.md) and relevant [architecture](docs/ARCHITECTURE.md), [decisions](docs/DECISION_LOG.md) and [roadmap](docs/ROADMAP.md) before development. Follow README, METHODOLOGY, CONTRIBUTING, LICENSE and NOTICE for research or distribution work.
- Compare ChatGPT's plan baseline and acceptance criteria with current code, schemas, identifiers, consumers and rights. Reconcile drift before editing. Flag material conflicts to the owner. A submitted plan alone grants no approval. Implement only owner-authorized scope. Require explicit human approval for major architecture or data model changes, destructive steps and pushes.

## Work and verify

- Make the smallest sound change. Preserve functionality, documentation, provenance flags, directed pairs, source notation, review boundaries and data integrity. Cite evidence for corrections. Never infer doctrinal proof from a link. Respect copyright, upstream licenses and attribution. Never put credentials, keys, personal details or private correspondence into handoffs. Treat docs as public.
- Run relevant existing checks and fix regressions. Add no tests unless requested. For site changes serve docs over HTTP and exercise affected flows, fetches and deep links. For data changes compare counts, identifiers, source records and derived outputs. For documentation verify links and Git scope. Report failures and checks skipped.

## Close the loop

- After substantive changes update affected documents and [change history](docs/CHANGELOG.md). Record decisions and move plan items to the correct state. Separate completed work from planned or partial work and state what passed, failed or remains untested.
- Refresh CHATGPT_SYNC.md for every material change. Give date and exact inspected commit, labeling any uncommitted delta. Use the last known baseline plus the handoff commit supplied separately to avoid self-reference. Link to detail and avoid repeating full histories or datasets.
- Follow the handoff procedure in CHATGPT_SYNC.md. Never claim delivery, publication or deployment without evidence. Be concise and report changes, checks and remaining risks.
