# Implementation status

2026-12-15 · [baseline and handoff](CHATGPT_SYNC.md)

**Implemented, browser behavior untested in this audit.** Website 1.9.0 has the five [documented pages](ARCHITECTURE.md), relationship and evidence searches, visualizations, guided study and local collections. The research package is Edition 1.

**Checked locally.** Inspected the 125 tracked paths, archive directory, SQLite edges definition, guide headings, site source and data. Parsed 90 JSON files. The 75 book files total 1,170,742 rows (580,351 A and 590,391 B). Adding 673 review rows matches the published 1,171,415. The 701 Deuterocanon–NT links overlap that total. Counts establish arithmetic agreement only. SQLite integrity, endpoint uniqueness and citation accuracy remain unverified.

Other counts include 201 topics, 38 Ignatius records, 14 pastoral entries, four Catechism parts, 16 registry records, 187 and 31 timeline events respectively, and 351 prophecy claims. These counts describe coverage, not scholarly endorsement.

## Partial coverage and technical debt

- The 73-book manifest selects EZK and JOL. EZE and JOE also have populated files. EZE.1.1 and EZK.1.1 both point to 2CO.12.1 with different support. Assess alias overlap and omitted results before normalization.
- Verse search misses incoming links stored only in other chunks. Its output still mentions web index 1.1. Some fetch failures yield empty arrays.
- The downloadable CSV has 33 records. JSON has 37 including pat-tatian, pat-theophilus, pat-minucius and pat-lactantius absent from CSV.
- README paths for unpacked data do not resolve here. Root release history stops at 1.0.0. See [methodology](../METHODOLOGY.md) for Esther/Daniel numbering and the upstream 207,636 versus 213,267 discrepancy.
- No tracked test runner or build configuration found. Deployment, browser compatibility, external links and redistribution rights were not validated. GitHub open-item search returned no results at audit time.
