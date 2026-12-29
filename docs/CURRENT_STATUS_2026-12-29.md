# aLive Bangladesh Coordinator — Current Evidence and Status

**Observation date:** 2026-12-29  
**Repository:** mdmahadyhasanruju-byte/alive-bangladesh-coordinator-meta-ai  
**Branch reviewed:** master  
**Current source commit:** 809cb5c79ef85ec6cb4dc7006b049507b617938a  
**Purpose:** distinguish preserved source, historical demo evidence, and current hosting status. This record is not a release, approval, or authorization to process real participant data.

## 1. Executive status

The GitHub repository contains a real coordinator-prototype implementation and historical synthetic demo evidence. It does **not** establish a live national platform, an official government service, a fully operating community programme, verified field outcomes, or a durable authenticated participant system.

The current Vercel project response reports live=false. Its newest production-target deployment is CANCELED. An older READY deployment from 2026-10-28 remains recorded as a rollback candidate. The latest source commit is not the commit in that older READY deployment.

**Current classification:** repository and prototype source preserved; historical production preview evidence exists; current production serving status not verified.

## 2. Source repository evidence

- Public repository: https://github.com/mdmahadyhasanruju-byte/alive-bangladesh-coordinator-meta-ai
- Default branch: master.
- HEAD at review: 809cb5c79ef85ec6cb4dc7006b049507b617938a.
- HEAD commit time: 2026-10-30T04:05:24Z.
- GitHub commit verification: verified=false, reason=unsigned.
- Open pull requests at review: none.
- The source contains localized Bangla, English, and Arabic route families, field-visit and review APIs, a demo store, evidence linking, extraction/transcription adapters, and synthetic dashboard/assessment surfaces.

The earlier 01_ECOSYSTEM_TRUTH.md inventory statement that an aLive implementation was NOT_FOUND referred to the supplied D:/E: inventory search scope. It was not proof of absence in every GitHub repository. This repository is now a directly inspected source location; the older inventory claim is retained as historical scope, not current repository status.

## 3. Vercel deployment evidence

Vercel project: alive-bangladesh-coordinator-meta-ai  
Project ID: prj_ecOx9edWwlRyJGw24zf0yOqbpWbI  
Team: mdmahadyhasanruju-5639s-projects

| Record | Value |
|---|---|
| Project status field | live=false |
| Latest production-target deployment | dpl_JBMz1YyUcDa9yrRbCi4j2bhq2Nr1 |
| Latest deployment state | CANCELED |
| Latest deployment created | 2026-10-30T04:05:28.684Z |
| Latest deployment source | GitHub master at 809cb5c79ef85ec6cb4dc7006b049507b617938a |
| Current GitHub commit signature | unsigned / unverified |
| Vercel error reference | verified-commits documentation |
| Older READY deployment | dpl_4ot3wnGyzXScdn4iGxbPfEU25pVP |
| Older READY created | 2026-10-28T04:44:32.883Z |
| Older READY source commit | aa71e1a0a9e446cbabb43ca923dbd179dd87e362 |
| Older READY alias | alive-bangladesh-coordinator-meta-a.vercel.app |
| Older READY classification | rollback candidate |

The latest deployment API response links to Vercel's verified-commits documentation, and GitHub marks the source commit unsigned. The exact cancellation reason was not returned by the deployment API; do not overstate it as independently confirmed.

The project domain list contains generated Vercel hostnames only. A read-only lookup for alive.meuus.org returned Project Domain not found. No custom domain for alive.meuus.org was verified in this review. The connected meUus.org Cloudflare Worker architecture observation on 2026-12-29 listed only meUus.org and www.meuus.org as custom domains; it did not show alive.meuus.org. A GitHub code search of the meUus.org source for alivebangladesh returned no results. The old plan to publish an aLive subdomain/redirect is therefore not shown as configured in the inspected current source/hosting records. This is not a complete DNS audit across every provider.

The historical READY deployment and October 28 HTTP checks do not establish that current master is serving, that the old alias is still publicly accessible, or that current routes and user flows work. The public web reader could not open the old alias during this review. No fresh full-route browser test was completed.

## 4. Prototype and data boundaries

### Recorded synthetic tests

docs/TEST_EVIDENCE.md records a 2026-10-26 deterministic synthetic run:

- Tests A–K: 11/11 passed.
- Three short scripted text fixtures: Bangla, English, and Arabic.
- A placeholder image; no real participant data or real locations.
- No Meta API request was made by the test run.
- Reported 100% evidence traceability and 0% deadline-hallucination rate apply only to those fixtures. They are not real-world performance metrics.

### Recorded browser E2E

docs/LIVE_E2E_TEST.md records three synthetic, text-only visits in one browser tab on 2026-10-26:

- All three reached a review screen and showed text evidence references.
- A demonstration reviewer label approved the internal ledger status.
- The test did not include audio or photo uploads, real participants, real locations, or external action.
- The record says data was moved to browser sessionStorage after an earlier cross-worker in-memory state problem. Tab closure clears the demo records.

This E2E record is historical evidence for that specific demo run, not current production verification.

### Current source limitations

- Server demo records use an in-memory Map; client-side demo records use browser sessionStorage. Neither is a durable participant database.
- The Supabase migration was not applied according to the repository's own submission checklist and implementation records.
- No authenticated reviewer identity or server-side reviewer role is implemented in the inspected review API. A caller-supplied reviewer label is not identity verification.
- The recorded AI-guide examples are scripted synthetic findings. The API route returns synthetic demo findings and states that no personal analysis is performed.
- The DLAS zero-level page is explicitly a simple reflective prototype; prompts are unvalidated and non-diagnostic.
- The 2026-10-26 tests and recorded E2E did not call Meta model APIs. Model identifiers in adapter configuration do not establish a live provider call or production quality.
- The repository records that the Wonder fallback was not wired and Image/SAM were not called in the demo.
- The pitch-page illustrations are labelled as illustrative AI-generated artwork in project records; they are not field photographs or evidence of real community conditions.

**Do not enter real participant data.** Authentication, durable storage, real consent records, retention/deletion, reviewer access, audit controls, security review, language-specific quality review, and local policy review must be completed before any real-data pilot.

## 5. Hackathon submission record

The README commit dated 2026-10-30 records:
- Team #126 and Startup Track.
- Submission ID f86f8d68-330f-4aee-8318-5e30c153f31e.
- A submitted timestamp of 2026-10-30.

SUBMISSION_CHECKLIST.md was last updated 2026-10-28 and recorded NOT SUBMITTED at that earlier point. It is retained as a pre-submission snapshot. This repository review did not independently verify the portal's current submission record, acceptance, judging result, finalist status, or any award. The public portal URL was not accessible to the public web reader. The recorded ID is therefore a repository-sourced submission reference, not proof of acceptance or success.

## 6. Decision boundary

Permitted conclusion:
- A bounded coordinator prototype exists in a public GitHub repository.
- Historical synthetic tests and a limited synthetic browser demonstration are recorded.
- The prototype architecture includes evidence-linked drafting and a human review step.

Not supported:
- National or government operation.
- A public participant-data collection service.
- Durable or authenticated case management.
- Verified real-world accuracy, impact, partnerships, or service coverage.
- Current production availability or current master deployment.
- Production readiness or permission to use real participant data.

## 7. Read-only scope

The 2026-12-29 review inspected GitHub source, repository documentation, Vercel project metadata, deployment records, domain records, and public URLs. It did not alter code runtime, deployment, hosting, domain, DNS, environment variables, secrets, Supabase resources, participant data, or external accounts. No email or external contact was sent.


## 8. Public pitch-page content that remains unresolved

The `/pitch` page renders `src/app/pitch/v2-markup.ts`. That file identifies itself as generated from `Alive-Bangladesh-V2-Professional.html`; the named HTML source is not present in the current Git tree. The generated markup still contains dated promotion language, including “Live App”, “Production”, “Ready to Submit”, “34 Pages Built Live”, and “verified by field, owned by community”. The same page includes a nearby note that the traceability and hallucination figures are from synthetic fixtures only, but the stronger hero and availability labels remain ambiguous against the current Vercel status.

This review did **not** edit the generated markup by hand. Repository AGENTS.md says the generated file should not be edited directly; the original HTML source needs to be recovered or the generator/source workflow deliberately reconstructed first. Until then:
- Treat those pitch-page availability and “verified by field” statements as historical promotional copy, not current production or field-validation evidence.
- Do not use the pitch-page “Live App” link or status badges as current deployment proof.
- Any future copy correction must preserve the original documentary and evidence record while explicitly distinguishing prototype evidence from real-world field validation.

## 9. Additional repository governance note

The current root listing did not include a LICENSE file. Public repository visibility does not by itself grant broad reuse rights; select and add a license only after a separate decision and approval.
