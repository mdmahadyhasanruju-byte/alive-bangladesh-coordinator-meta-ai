# aLive Bangladesh — Evidence-Linked Coordinator Prototype

**Project record:** Meta Global AI Developer Hackathon 2026 · Build for Your World · Startup Track  
**Repository-recorded submission:** 2026-10-30 · Team #126 · Submission ID f86f8d68-330f-4aee-8318-5e30c153f31e  
**Current status snapshot:** 2026-12-29 · Prototype source preserved; current production serving status not verified.

> **Founder aspiration:** Anyone can continue from anywhere he or she stands. This is a direction for the broader meUus human-development vision, not a claim that this prototype provides a national service or that every person can currently access coordinated support.

aLive Bangladesh is a narrow, evidence-linked coordinator prototype connected to the wider meUus vision. It demonstrates how a consented sample input can be converted into a source-linked draft for a human reviewer. It is not an official Government of Bangladesh platform, public authority, national registry, emergency service, operating community programme, or proof of real-world impact.

## What this prototype demonstrates

The intended workflow is:

1. Receive a text sample or, where configured, an audio sample.
2. Check the submitted consent flags and validate input size and format.
3. Transcribe or extract a limited set of structured fields.
4. Attach source references to draft statements and retain missing information instead of inventing it.
5. Present the draft for a human reviewer to correct, reject, or mark as approved in the demonstration ledger.

A demonstration approval changes an internal prototype status only. It does not verify an external outcome, allocate resources, contact a participant, publish a commitment, or send a message.

## Current source and deployment status — 2026-12-29

The public GitHub repository exists and its current master head is 809cb5c79ef85ec6cb4dc7006b049507b617938a (2026-10-30). That establishes source presence, not current production availability.

The connected Vercel project alive-bangladesh-coordinator-meta-ai (prj_ecOx9edWwlRyJGw24zf0yOqbpWbI) returned:

- Project status field: live: false.
- Latest production-target deployment: dpl_JBMz1YyUcDa9yrRbCi4j2bhq2Nr1, state CANCELED, created 2026-10-30, with source metadata pointing to the current master commit.
- GitHub marks that current master commit as unsigned / unverified. Vercel's cancelled deployment links to its verified-commits documentation; the API did not return a precise cancellation reason.
- An older READY deployment exists: dpl_4ot3wnGyzXScdn4iGxbPfEU25pVP, created 2026-10-28 from commit aa71e1a0a9e446cbabb43ca923dbd179dd87e362. Its Vercel alias is alive-bangladesh-coordinator-meta-a.vercel.app; Vercel marked it as a rollback candidate.
- The current project domain list contains generated Vercel hostnames only. A lookup for alive.meuus.org returned “Project Domain not found”; no current custom-domain attachment was verified.
- A fresh browser check of the older alias and routes could not be completed in this review.

Therefore, the URL below is retained as the **historical READY deployment alias**, not represented as a currently verified production service:

- Historical deployment alias: https://alive-bangladesh-coordinator-meta-a.vercel.app

No deployment, promotion, rollback, custom domain, DNS, or hosting setting was changed during this review. See the dated status record at docs/CURRENT_STATUS_2026-12-29.md for the full evidence boundary.

## Demo evidence and limitations

The repository's recorded tests and end-to-end checks are deliberately narrow:

- Tests A–K: 11/11 passed in deterministic synthetic mode.
- Test fixtures: three short scripted text samples in Bangla, English, and Arabic, plus a placeholder image.
- The recorded test run made no Meta API request and used no real participant data, real recordings, or real locations.
- The 100% traceability and 0% deadline-hallucination figures apply only to those synthetic fixtures. They are not real-world model-quality metrics.
- The 2026-10-26 browser E2E record describes three synthetic, text-only visits in one browser tab. It does not prove audio transcription, real-world extraction accuracy, durable storage, multi-user isolation, or external outcomes.

Current implementation boundaries found in the repository:

- The demo store uses an in-memory map on the server and browser sessionStorage for the client-side record. It is not durable storage and may be lost when a server process restarts or the browser tab closes.
- Supabase client and SQL planning artifacts exist, but the repository records that the migration was not applied and durable authenticated storage was not configured.
- The review API has no server-side reviewer authentication. A reviewer label is supplied by the caller; it must not be interpreted as a verified identity or professional role.
- The AI-guide and assessment surfaces use scripted synthetic examples. The assessment prompts are unvalidated reflection material, not a diagnostic, clinical, employability, or human-worth instrument.
- The recorded E2E test did not call a live Meta model API. Model identifiers in configuration are not proof that every model was used. The submission checklist records that the Wonder fallback was not wired and Image/SAM were not called in the demo.
- The four artwork images on the pitch page are AI-generated illustrations. They are not documentary photographs, field evidence, or proof of community impact.
- No real participant data should be entered. Do not use this prototype for real field visits until authentication, storage, consent, retention, access, reviewer, deletion, and local policy gates have been completed and tested.

## Submission record — historical, not independent acceptance proof

The README's 2026-10-30 commit records the submission ID, Team #126, Startup Track, and a submitted timestamp. The older SUBMISSION_CHECKLIST.md was last updated on 2026-10-28 and records the earlier pre-submission state as “NOT SUBMITTED”; it is a historical snapshot, not a later correction. The public submission URL has not been independently verified in this 2026-12-29 review because the portal page was not accessible to the public web reader. Current judging, acceptance, prize, or finalist status is not claimed.

- Submission ID recorded in repository: f86f8d68-330f-4aee-8318-5e30c153f31e
- Submission URL recorded in repository: https://cerebralvalley.ai/e/meta-ai-developer-hackathon/hackathon/f86f8d68-330f-4aee-8318-5e30c153f31e (not independently accessible in the 2026-12-29 review).
- YouTube documentary: https://youtu.be/BvJYe5-Hevo
- Repository: https://github.com/mdmahadyhasanruju-byte/alive-bangladesh-coordinator-meta-ai

## Relationship to meUus

aLive Bangladesh is a connected meUus initiative and a narrow coordinator prototype, not a replacement for any of the four separate domains:

- meuus.org — public foundation and understanding.
- meuussoul.com — learning and knowledge.
- meuus.app — reflection and action.
- rujbel.org — founder archive and provenance.

The nine pillars are ecosystem directions, not nine operating services. aLive Bangladesh is not a national government system, and the prototype does not establish public authority, official data collection, national coverage, partnerships, validated impact, or a live support network.

## Repository structure

    src/app/          Next.js route and page source
    src/adapters/     Server-side model adapter configuration and integration code
    src/core/         Evidence, extraction, draft, and ledger logic
    src/db/           Demo store and database client/schema artifacts
    src/layers/       Prototype intelligence and ecosystem layers
    public/demo/      Synthetic fixtures and demonstration assets
    public/images/    Illustrative artwork and UI assets
    docs/             Test evidence, E2E record, and architecture notes
    tests/            Deterministic synthetic tests
    supabase/         Planned schema and migration artifacts
    scripts/          Test runner and repository scripts

## Development

The repository uses pnpm 10.34.6.

    pnpm install --frozen-lockfile
    pnpm test
    pnpm lint
    pnpm build

These commands describe the repository's configured checks. They were not executed during the 2026-12-29 read-only review.

## Safety and governance

- Synthetic data only until a separately authorized and validated real-data pilot exists.
- Consent must be informed, specific, and revocable; the current prototype's consent controls are not evidence of full legal or operational compliance.
- Every extracted statement must remain traceable to its source; uncertainty and missing information must remain visible.
- Human review is mandatory for any draft. No automatic action, resource allocation, publication, or external communication is authorized.
- Do not collect or enter names, contact details, faces, precise locations, private stories, medical details, or other sensitive participant information.
- Do not claim government authority, national coverage, clinical validation, real-world accuracy, durable records, authenticated review, or verified outcomes.

---

*Bismillah · aLive Bangladesh · A bounded prototype within the meUus human-development direction · Claim ≤ Evidence*
