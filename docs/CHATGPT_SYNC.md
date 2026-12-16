# Veritas Catholica Scripturae (VCS) · ChatGPT handoff

Last repository snapshot prepared 2026-12-15 against [GitHub main at 4461cf8d9e9a1d93360b84f558bef25240fb0320](https://github.com/cftrevizo/Veritas-Catholica-Scripturae/commit/4461cf8d9e9a1d93360b84f558bef25240fb0320). Local HEAD matched. The initial eight documentation files are a local addition to that baseline. Delivery to ChatGPT and publication remain unconfirmed.

## Purpose and boundaries

The Catholic 73-Book Scripture Cross-Reference Concordance, Edition 1, reconciles established datasets to make Catholic and Deuterocanonical links visible and auditable. Preserve source evidence independently of interpretation. A relationship alone establishes neither quotation nor doctrine. [Project overview](../README.md) · [Methodology](../METHODOLOGY.md)

## Current system

* Website 1.9.0 is a static HTML/CSS/JavaScript application under docs/. assets/ contains browser scripts, styles and images. data/ contains JSON and a CSV export. Native fetch, SVG, sessionStorage and localStorage support search, visuals and personal study. No application server or build step identified.
* Root Markdown governs research and rights. The Edition 1 ZIP contains SQLite, compressed CSV, workbook, guides and maps. study-guides/ and visualizations/ hold standalone material. SQLite edges keys directed from\_ref and to\_ref pairs and retains source flags. The browser reads separate book files with endpoints, level, provenance and votes.
* Implemented in source, browser checks pending. Home offers book and verse lookup, unified evidence search, Deuterocanon links, maps and timelines. Other pages cover 201 topics, guided study and saved collections, 37 library records, 16 miracle records and methodology. [Architecture](ARCHITECTURE.md)
* Verified by parsing files. Book rows comprise 580,351 multi-source and 590,391 single-source links. With 673 separate review items the total matches 1,171,415. The 701 Deuterocanon–NT links are a subset.

## Sources and rights

NEUU supplied OpenBible and SoulLiberty/TSK material reconciled with The Catholic Bible package. Preserve Douay-Rheims attribution and distinguish NA27-authored review items. Study material links to patristic, magisterial, Catechism and Ignatius resources. Retain citations, recognition levels and licensing metadata. Original VCS compilation and documentation carry CC BY 4.0. Check upstream terms before reuse, especially third-party text and images. [License](../LICENSE.md) · [Notice](../NOTICE.md)

## Partial work and priorities

Verse lookup has incomplete inbound coverage. Investigate EZE/EZK and JOE/JOL across 75 files for 73 listed books. Compare the 33-row library CSV with JSON. Review numbering for Esther and Daniel, upstream count differences, outdated labels and archive paths. Database integrity, browser behavior and deployment remain unverified. Start with browser validation, then reconcile identifiers and exports before changing search. [Status](PROJECT_STATUS.md) · [Proposed roadmap](ROADMAP.md)

## Repeatable handoff

1. Use [GitHub main](https://github.com/cftrevizo/Veritas-Catholica-Scripturae/tree/main) as the authoritative accepted state. The [decision log](DECISION_LOG.md) records the static publication model and owner-controlled handoff. No automatic transfer runs.
2. At each ChatGPT planning session read the latest docs/CHATGPT\_SYNC.md from main or replace the project copy with the current file and supply its revision. Label local previews explicitly. If main has advanced, inspect intervening changes before relying on this snapshot. If inaccessible, request the current snapshot and SHA.
3. ChatGPT returns a proposal using [IMPLEMENTATION\_PLAN.md](IMPLEMENTATION_PLAN.md). Pass it to Codex with the owner's decision. Codex follows [AGENTS.md](../AGENTS.md), checks drift, implements approved scope and reports verification. Keep secrets and private information out of both directions.
4. Refresh affected documents, [change history](CHANGELOG.md) and this snapshot after material changes. Push only with owner approval. Supply the resulting commit alongside the refreshed snapshot and have ChatGPT identify the revision it used. Until acknowledged, treat receipt as unknown.

## VCS Project Synchronization Protocol

The GitHub repository cftrevizo/Veritas-Catholica-Scripturae is the authoritative source of truth for this project.

At the beginning of substantive development planning, review the latest docs/CHATGPT\_SYNC.md and identify its Git revision. Consult additional repository documentation only as needed.

Do not assume that proposed features have been implemented. Distinguish completed, tested, untested, partially implemented and planned functionality.

Prepare development instructions for Codex using the structure defined in docs/IMPLEMENTATION\_PLAN.md. Include objectives, scope, affected components, constraints, acceptance criteria and verification requirements.

Preserve Catholic theological accuracy, scholarly integrity, source traceability, copyright compliance and existing functionality.

The project owner retains final approval authority over major architectural decisions, implementation scope and publication.

When repository information conflicts with prior conversation history, verify against the current GitHub revision and identify any discrepancies.

