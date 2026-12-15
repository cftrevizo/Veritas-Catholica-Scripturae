# Architecture of website 1.9.0 and Edition 1

## Research package

The [README](../README.md) describes the logical distribution. In this checkout the [Edition 1 ZIP](../Veritas_Catholica_Scripturae_Edition_1_COMPLETE.zip) contains SQLite, compressed CSV, Excel index, two diagrams and two guides. Standalone guides and images live in study-guides/ and visualizations/. No database server or generation pipeline is tracked.

SQLite edges is WITHOUT ROWID with a composite primary key (from_ref, to_ref), both TEXT. Integer columns openbible, souliberty, douay, na27, openbible_votes, generated_reverse and catholic_package default to zero. Direction matters. The web projection reduces this detail. Preserve the underlying flags when reconciling records. See [methodology](../METHODOLOGY.md).

## Browser runtime

Serve docs/ over HTTP. Five HTML entry points load shared assets/style.css and page-specific classic scripts. Native DOM, fetch, SVG and browser storage handle interaction. No package manifest, bundler, server API or runtime SQLite connection appears in this tree. Preserve script order and relative paths.

| Entry | Responsibilities and dependencies |
| --- | --- |
| [Home](index.html) | app.js loads book summaries and selected chunks, review and Deuterocanon data. timeline.js, concept-maps.js and deutero-bridge.js support exploration. evidence-search.js and its controls group results. Miracle scripts augment search and navigation. |
| [Topics](topics.html) | topics.js connects Scripture, Catechism and sources. Evidence chains, patristic citations, miracle links and study-tools.js add context, guided study and local collections with copy, print and export. |
| [Library](source-library.html) | source-library.js and source-related-navigation.js expose provenance and related topics. CSV is a separate download. |
| [Registry](miracle-registry.html) | miracle-registry.js displays records with recognition levels and sources. |
| [Method](sources.html) | Static research explanation, limitations and links. |

## Data contracts under data/

- books.json lists book codes, labels, counts and metadata. books/CODE.json arrays contain [from, to, level, source label, votes]. References use BOOK.chapter.verse. A and B distinguish multi-source and single-source support. review.json isolates R. deutero_nt.json is an overlapping subset.
- searchVerse checks both endpoints within one source-book file and review.json, then requests at most 250 displayed rows. Unified evidence search uses a separate sessionStorage index of study metadata. Study collections use localStorage. Neither store synchronizes projects.
- faith_topics.json pairs human reference labels with canonical anchors. source_library.json wraps records with IDs and provenance. Consult the CSV header for export fields. Catechism, pastoral, Ignatius and miracle files carry their own source metadata.
- timeline.json and timeline_c1_5.json have separate event lists. Check consumers before editing either. matrix.json aggregates book pairs. visual_experience.json, constellation_chapters.json and messianic_prophecy.json supply visual subsets and claims. A diagram is insufficient to reconstruct the master.
