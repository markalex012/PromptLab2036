# Analytics roadmap

Requested 2026-12-03. Planned, not implemented.

## Public counters
Real aggregated unique registered users, completed assessments, completed practical missions, academy graduates. Never fabricate counts. Distinguish anonymous visitors, estimated unique browsers and authenticated users.

## Private administrator dashboard
Daily/monthly visitors, new/returning users, coarse country, language, device class, page popularity, assessment starts/completions, difficulty and competency scores, item-level correct/distractor selection rates, abandonment, learning conversion, purchases and revenue.

## Proposed architecture
Keep GitHub Pages frontend. Evaluate Supabase (Postgres, Auth, server-side functions, row-level security) for authenticated progress, validated event ingestion, aggregate counters and commercial entitlements. Optionally use privacy-oriented web analytics for anonymous traffic. Use pseudonymous IDs, event IDs for deduplication, timestamps, item IDs and version IDs. Do not collect free prompt text, private personal content or unnecessary identifiers. Separate payment records from analytics; enforce admin authorization server-side. Public endpoints return aggregates only. Define retention, consent and privacy notices before deployment. Validate current vendor pricing and applicable privacy requirements before selection.

## Sequence
Finish learning content; define event schema and metric definitions; implement backend and authentication; instrument web and future mobile clients; test deduplication, authorization and data deletion; publish actual public counters and private dashboard. Existing localStorage results remain local unless users explicitly choose migration. No advertising trackers.
