# Ecosystem Truth and Evidence Boundaries

## Inventory claims supplied for this pen phase

The following claims were supplied in the task brief and are recorded as **FOUNDER-SUPPLIED / NOT YET VERIFIED in this document**. Evidence references AUD-001 through AUD-007 were requested, but their underlying records were not located in the focused workspace inventory search. Do not treat this summary as proof of repository state or completeness.

| Claim | Current record here | Evidence reference |
|---|---|---|
| E drive workspace is not a Git repository | FOUNDER-SUPPLIED; not independently verified here | AUD-001, AUD-002 (details pending) |
| D drive ecosystem location is not a Git repository | FOUNDER-SUPPLIED; not independently verified here | AUD-003, AUD-004 (details pending) |
| Domain repositories are `01_meuus.org`, `02_meuussoul.com`, `03_meuus.app`, and `04_rujbel.org` | Names appear in the workspace’s saved D inventory listing; repository identity and current state are not verified by that listing alone | AUD-003–AUD-006 (details pending) |
| `03_meuus.app` uses pnpm and includes a control app plus `codex-core`, `ecosystem-kernel`, `shared`, and `ambient-audio` packages | Names appear in the saved E inventory listing; package manager and current source state remain to be checked from the repository itself | AUD-005, AUD-006 (details pending) |
| aLive Bangladesh coordinator-agent implementation was not found in the inventoried locations | Supplied as `NOT_FOUND`; search scope and method have not been furnished here | AUD-007 (details pending) |

## Workspace inventory artifacts consulted

- `E:\CREATION_meUus\Powershell output\E_CREATION_meUus_inventory.txt`
- `E:\CREATION_meUus\Powershell output\D_MEUUS_ECOSYSTEM_inventory.txt`
- `E:\CREATION_meUus\meuus_inventory_20261026.csv`

These are saved inventory artifacts, not live filesystem checks of D: and do not by themselves prove Git status. A focused text listing search showed the four domain directory names in the D inventory and the named packages in the E inventory. Full repository status, branch, remotes, and working tree were not checked for this task.

## Interpretation

“aLive NOT_FOUND” means no matching implementation was reported by the supplied inventory claim; until AUD-007 and its search scope are reviewed, it does not prove absence across all drives, archives, providers, or historical material. Any new work must begin as a candidate and be compared with relevant existing material before promotion. The four meUus domains remain distinct: public foundation (`meuus.org`), learning (`meuussoul.com`), participant application (`meuus.app`), and private founder archive (`rujbel.org`).

## Evidence needed to upgrade these claims

Attach or identify AUD-001–AUD-007, record paths and timestamps, inspect Git metadata read-only, and document the search roots and exclusions behind `NOT_FOUND`. Keep source presence, canonical authority, staging, and public-live status separate.

## Focused GitHub and deployment verification — 2026-12-29

This section records a later, focused source and hosting inspection. It does not rewrite the earlier D:/E: inventory scope or treat repository presence as production readiness.

### Source now located

- Public repository: `mdmahadyhasanruju-byte/alive-bangladesh-coordinator-meta-ai`.
- Default branch: `master`.
- HEAD at review: `809cb5c79ef85ec6cb4dc7006b049507b617938a`, dated 2026-10-30.
- The current repository includes the coordinator prototype, synthetic fixtures/tests, README, API handlers, prototype dashboard/assessment pages, and documentation.
- GitHub reports the HEAD commit as unsigned / unverified.

The earlier AUD-007 “NOT_FOUND” note remains valid only as the historical conclusion of its supplied D:/E: inventory scope. It does not describe this later-identified GitHub repository.

### Hosting status

Vercel read-only inspection on 2026-12-29 returned project `alive-bangladesh-coordinator-meta-ai` (`prj_ecOx9edWwlRyJGw24zf0yOqbpWbI`) with `live=false`.

- The latest production-target deployment is `dpl_JBMz1YyUcDa9yrRbCi4j2bhq2Nr1`, created 2026-10-30 and state `CANCELED`; its source metadata points to the current master commit.
- An earlier deployment, `dpl_4ot3wnGyzXScdn4iGxbPfEU25pVP`, was READY on 2026-10-28 from commit `aa71e1a0a9e446cbabb43ca923dbd179dd87e362`. It is flagged as a rollback candidate and must not be treated as the current master deployment.
- The Vercel project domain list contains generated Vercel hostnames only. A lookup for `alive.meuus.org` returned “Project Domain not found”.
- The cancelled deployment links to Vercel's verified-commits documentation; GitHub also reports the triggering commit unsigned. The API did not return a precise cancellation reason.
- No fresh route-by-route browser test was possible. Current production availability is not established.

### Prototype evidence boundary

- docs/TEST_EVIDENCE.md records 11/11 deterministic tests on synthetic fixtures only; it reports no live Meta API request in that test run.
- docs/LIVE_E2E_TEST.md records three synthetic, text-only visits in one browser tab on 2026-10-26. Tab-scoped sessionStorage is not durable storage.
- The review API has no server-side reviewer authentication; a caller-supplied reviewer label is not a verified identity.
- The assessment and AI-guide surfaces are prototype/synthetic and do not establish diagnosis, validated measurement, personalized AI, or automated decisions.
- No real participant data, real field outcome, government authorization, national coverage, or official service is evidenced by this repository review.

See [docs/CURRENT_STATUS_2026-12-29.md](CURRENT_STATUS_2026-12-29.md) for the full dated record and verification limits.
