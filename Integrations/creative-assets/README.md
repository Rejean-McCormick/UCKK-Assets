# Creative asset candidate intake — proposed offline handoff

**Status:** `TARGET_DESIGN` / `PROPOSED_CONTRACT` — **not an adopted production API and not a UCKK canon change**. This belongs to the UCKK asset/documentation library, **not a Moodle importer, background ingestion service, or authoring authority**.

## Producer and consumer boundaries

- **Karacter:** an author explicitly exports a limited fictional-character excerpt. It retains author control and does not export private workspace backups or image bytes through this candidate flow.
- **Kolor:** an artist explicitly exports local colored PNG roles and a role-level manifest. The candidate file references two exported PNGs with SHA-256 checksums per available role. Studio visual review is distinct from UCKK editorial approval.
- **UCKK-Assets:** an authorized human editor may **inspect** a candidate and decide whether to create a separately approved, licensed, versioned UCKK asset. Merely copying candidate JSON or passing JSON Schema validation must cause **no** automatic mutation of `UCKK_Canon_v4/`, course material, Moodle, or public pages.
- **Ékole and Kontexte:** separate consumers whose import contracts/rights are not supplied in this branch. Do not claim that their applications read this draft interchange format.

## Proposed interchange structure

The relative file [`candidate.schema.json`](candidate.schema.json) defines the **draft exchange shape**, not an adopted canonical schema. Both producers can generate `koa.creative-asset-candidates/draft-1` records containing:

- `producer`, `target`, `status=candidate` and a list of discrete items;
- each item's scoped `source_id`, asset `kind`, title, locale and original source format;
- `studio_review`, which may be `reviewed` or `not_reviewed`, and `uckk_review=pending` **always**;
- `rights.status=unverified`, with `license` and `attribution` set to `null` until a separate human review process explicitly supplies them in the **UCKK-owned acceptance record**;
- optional relative PNG paths and their immutable SHA-256; Karacter's character-only excerpt has an empty `files` array;
- bounded producer metadata under `content`, which is **untrusted narrative/visual proposal text**, not an authoritative UCKK assertion.

The schema itself does not establish authorship, ownership, licensing, consent, cultural appropriateness, media safety, or release permission. File paths are relative to the **Kolor export directory**, not an instruction to copy them into this repository. SHA-256 verifies supplied bytes only.

## Manual UCKK acceptance sequence

1. Receive a draft JSON and any referenced PNGs **outside the canonical corpus**; record the original source version, source repo and original package hash.
2. Validate shape using a JSON Schema Draft 2020-12-compatible validator, then independently verify each provided file digest and confirm paths remain inside the received package directory.
3. Inspect the images and text for audience suitability, cultural context, accessibility and unacceptable representations. Do not assume that `studio_review=reviewed` means institutional approval.
4. Establish human ownership, explicit redistribution/adaptation **license**, attribution, any consent and UCKK course/asset scope. Reject unknown/unclear rights instead of guessing a license.
5. Create a new **UCKK-owned acceptance record** with reviewer, decision, accepted revision, source package digest, rights evidence, approved destination and publication classification. A rejected candidate remains outside UCKK canon. This step is deliberately **not coded** in the non-software library.
6. Only after UCKK authorization, commit approved public-facing assets to the appropriate library location as a separately reviewed change. Any Ékole/Kontexte/Moodle import requires **its own** consumer contract and permission.
7. Replacements are new versioned editorial decisions; never overwrite a course or public release silently.

## Non-goals and negative cases

- Schema validation must **never** set UCKK approval, issue institutional credentials, modify files in `UCKK_Canon_v4/`, or publish a page.
- No private portrait, sensitive student likeness, unlicensed external source or unsupported clinical/psychological claim is automatically permitted.
- A missing PNG, wrong checksum, path traversal, duplicate conflicting source ID, unsupported format or unknown locale makes a proposed package ineligible for acceptance.
- The source app's local backup, source code or `.git` metadata is never a prerequisite for manual asset review.

## Handoff to the education branch

The **Branch 06** owners must review adoption of any actual `UCKK-Assets → Ékole/Kontexte` content-pack schema, with separate curriculum, rights, translation and classroom acceptance tests. This document is a proposed input for that decision, not an implemented live interface.
