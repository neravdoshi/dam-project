# Personal DAM / Storage / Backup Architecture — Master Plan

**Status as of:** 2026-06-20
**Purpose:** Single source of truth for this project's decisions, inventory, and progress. Update this file as you go — don't trust memory across sessions, that's exactly the problem this project is fixing.

---

## How to Use This File

- Check off `[ ]` → `[x]` as steps complete.
- Add dated notes under "Session Log" every time you work on this, even briefly.
- If something contradicts an earlier decision, don't silently overwrite — add a note explaining what changed and why.
- This file is the antidote to "I lost track" — if it's not written down here, assume it didn't happen.

---

## Stage 1: Architecture — DECIDED

- **Source of truth:** Synology DS218 NAS (organizational hub)
- **NAS redundancy:** Confirmed SHR-1 (1-drive fault tolerance), 2x 1.8TB drives, Healthy. ✅ Safe.
- **NAS capacity:** 1.8TB total, ~584GB free as of inventory. Tight.
- **Device roles:**
  - Mac mini (M4, 16GB RAM) → work cache / primary client, NOT long-term storage
  - iPad Pro → ingest + consumption
  - **iPhone (NEW — added late, was missing from original inventory)** → active daily phone, 512GB used, primary camera likely
  - Samsung phone → secondary ingest (~38GB photos/media)
  - Samsung tablet → secondary ingest/consumption
  - External SSD (4TB APFS, ~672GB used before consolidation) → **temporary dedup staging area** (provisional, not yet permanent architecture)
  - External USB HDDs → future backup target (not yet provisioned)
  - USB/SD cards → transient transport only
- **Capacity decision:** Option B selected — NAS holds organization + active data, external SSD may become permanent bulk/cold tier IF needed. **Final call deferred until real post-dedup numbers are known (post Stage 4).**
- **Cloud:** Local-first confirmed. IDrive for Mac found installed on Mac mini — confirmed DORMANT (one snapshot, Aug 17 2025), not an active backup. No live cloud dependency found so far.

---

## Stage 2: Folder Architecture — DECIDED (provisional re: storage location)

Top-level structure (hybrid: type-first, domain subfolders):
```
00_Staging/
01_Photos-Videos/ (Photos/By-Date, RAW-Originals, Albums, Screenshots, Videos)
02_Documents/ (Finance, Insurance, Medical, Education, Employment, Home, Legal, Personal, Technology, Reference)
03_Books-Media/ (Books, Music, Presentations)
04_Projects/ (Code, Creative, Personal-Projects)
05_Downloads-Inbox/
06_Archive/ (Completed-Projects, Old-Devices, Superseded-Versions, Compressed-Archives)
07_Apps-Data/
08_System-Backups/
```

**Special handling flags:**
- Medical/Legal-Identity/Finance-Taxes → sensitive, consider encryption-at-rest (Stage 5 decision)
- Code/ → NEVER run general dedup on `.git` folders; consider git remotes as real backup
- Compressed-Archives → opaque to search/dedup; extract-and-file where feasible
- Screenshots → short retention value, separate periodic review policy (Stage 8)

**Open items:**
- [ ] Confirm Code/ work folder structure once Stage 4 done
- [ ] Decide Documents/Work/ subfolder shape (client-based vs employer-based) — need more context from user

---

## Stage 3: Naming Conventions — NOT STARTED

---

## Stage 4: Deduplication — IN PROGRESS

### Matching techniques — what each catches, when to use it

| Technique | Catches | Misses | Role in pipeline |
|---|---|---|---|
| File size (pre-filter only) | Nothing on its own | N/A | Cheap filter before checksum, not a decision method |
| Checksum (SHA-256) | Byte-identical files | Anything re-encoded/resized/recompressed | Pass 1 — zero false positives, safest tier |
| Metadata (EXIF: timestamp, GPS, camera model) | Same origin, re-saved/re-exported | Screenshots, WhatsApp (strips EXIF) | Pass 2 — catches re-exports checksum misses |
| Perceptual hash (pHash/dHash) | Resized/recompressed/minor-edit copies (WhatsApp, etc.) | True edits may register as "different enough" | Pass 3 — main tool for WhatsApp/recompression problem |
| AI similarity (embedding-based) | Burst-mode clusters, reframed same-subject shots | Slow at scale; needs tuned threshold | Pass 4 — OPTIONAL, scoped only to pre-clustered candidates, never full-library pairwise |

Run as a sequence, cheapest/most-certain first — each pass only operates on what the previous pass didn't already resolve.

### Decision rules — delete / archive / retain

**Delete (after quarantine hold, never immediately):**
- Exact checksum match, redundant copy, no information lost by removing one
- Pure cache/junk (`.thumbnails`, `.gs`, app-generated cache folders) — not real duplicates, just artifacts that shouldn't be in the archive at all

**Archive (move to `06_Archive/Superseded-Versions/`, not deleted):**
- Burst-mode near-duplicates where one is clearly "the keeper" — archive the rest, don't delete (subjective, may want a different frame later)
- Lower-quality/recompressed copy where a higher-quality original exists elsewhere (e.g., WhatsApp copy + full-res Camera original) — keep original live, archive the degraded copy

**Always retain both, never flag as duplicate:**
- Same photo edited two different ways (e.g., B&W + color conversion) — perceptual/AI passes will likely cluster these; that's correct, they should surface for review, but the rule is: if both show *deliberate* edit differences (not just recompression artifacts), keep both, tag as a related pair
- RAW + processed JPEG pairs — match by filename-stem, treat as paired files, never as duplicates despite identical timestamps

### Safety rule — nothing auto-deletes, ever

Every match — even 100% checksum-certain — results in a **move to quarantine**, never direct deletion. Checksum-certainty only changes which quarantine subfolder it lands in and how light the review can be.

**Quarantine structure:**
```
00_Staging/Dedup-Quarantine/
├── 01_Exact-Duplicates/        (checksum-confirmed — fast batch review)
├── 02_Metadata-Matches/         (same origin, different bytes)
├── 03_Perceptual-Near-Dupes/    (visually similar — needs real human review)
├── 04_AI-Similarity-Clusters/   (burst/scene clusters — needs real human review)
└── 05_Pure-Cache-Junk/          (thumbnails/cache — safe to clear fastest)
```

**Hold period before permanent deletion: 30 days for Tier 1 (exact matches), 60 days for Tiers 2-4.** Rationale: Tier 1 is essentially zero-risk; Tiers 2-4 involve real judgment calls, and the realistic failure mode is rushed batch-review regret, not algorithm error — 60 days gives room to recover from your own review mistakes, not just the tool's.

Log every quarantine action (source path, destination, match type, confidence) to a file as it happens — this is the audit trail and undo mechanism.

### Tools — final decision

- **Gemini 2** (MacPaw, $4.95/mo) — photo review pass. CONFIRMED local-only processing, no cloud upload required for matching. Use for the one-time heavy lift given review-UI speed; subscribe, do the big pass, cancel before renewal if not needed ongoing.
  - **CRITICAL SETTING: manual review mode only. NEVER use "Smart Clean" auto-apply.** Results go to Trash (recoverable), not permanent delete.
  - Needs Full Disk Access / Files-and-Folders permission for external SSD — check System Settings → Privacy & Security if it can't see the drive.
- **rmlint / fdupes** (free) — general file dedup (Documents, Music, Code, non-photo). Checksum-based, generates scripts rather than auto-deleting — fits the safety rule natively.
- **czkawka/Krokiet** (free) — backup option for perceptual-similarity pass if needed outside Gemini 2, or for ongoing ad-hoc use post-cleanup.
- Compute runs from **Mac mini (M4)**, never the NAS directly — NAS CPU (Realtek RTD1296) is too weak; NAS is storage, not compute, for this project.

### Burst photos / WhatsApp / screenshots — specific handling

- **Camera bursts:** checksum-differ, but cluster under perceptual/AI similarity. Never auto-pick "the best" — surface whole cluster for a quick human glance, archive the rest (don't delete).
- **WhatsApp re-compression:** strips EXIF, checksum/metadata both miss it — only perceptual hash catches it. Rule: if a high-res original with EXIF exists elsewhere, the WhatsApp copy is always the one quarantined, never the original (prefer-larger-file-size / prefer-has-EXIF as tiebreakers in tooling).
- **Screenshots vs. originals:** filter screenshots OUT before running photo-dedup at all (filename pattern or device-resolution dimension match) — handle as a separate, lower-stakes cleanup pass per Stage 2's screenshot policy, not mixed into the main photo comparison pool.

### Realistic time estimate (Mac mini M4, files staged on SSD, not over network)

| Pass | Estimate (~80-100k photos) |
|---|---|
| Checksum (full hash) | 2-4 hrs |
| Metadata matching | 1-2 hrs |
| Perceptual hashing | 4-8 hrs (main cost center) |
| AI similarity (scoped to clusters only) | 2-6 hrs, separate session |

**Total: one overnight run (8-12 hrs) for checksum+metadata+perceptual combined.** AI similarity, if used, is a second separate overnight run scoped only to flagged clusters. **Avoid:** full-library pairwise AI similarity (scales ~quadratically, risks multi-day runtime) and running directly against the NAS over network instead of SSD-staged local files.

### Checkpoint / resume design (not yet built — TODO)

- Every file's checksum/metadata/pHash result written to a **persistent SQLite database** immediately on completion, not batched at the end
- Before processing any file, check if already in the DB — skip if yes. This alone makes the pipeline resumable from any interruption (crash, power loss, Ctrl-C) without redoing completed work
- Separate log file for start/stop times and per-file errors (corrupted file, permission issue) — distinguishes "crashed" from "why it crashed"
- Process in deterministic order (alphabetical path or mtime) — makes "how much is left" predictable, avoids random/parallel ordering confusion

### Important dependency

**Do not run the dedup pass until the full consolidation checklist (below) is complete, including the iPhone.** Running Gemini 2 against a partial pool (e.g., missing the iPhone's 512GB) risks drawing wrong conclusions about what's "safe to delete" and would likely require a second full pass once missing sources are added — costing more total time than waiting.

### Known complications discovered during inventory
- Multiple PRIOR, UNTRUSTED organization/dedup attempts found — explicitly decided to discard/ignore all of them, treat their outputs as raw unsorted material:
  - SSD: `organize_photos_batch.sh`, `debug.sh` → produced `MPhotos` (partial year-sort)
  - iPad Möbius Sync: `delete_duplicates.sh`, `delete_duplicates_1.sh` → unknown if ever executed, unknown effect
- **Known risk:** delete scripts on iPad may have already run at some point — no way to verify what (if anything) was already deleted. Cannot be fixed retroactively. Mitigation: cross-reference overlapping sources against each other since each may be missing different things.

### Master Source Inventory (for consolidation into SSD staging pool)

| # | Source | Location | Size/Count | Status |
|---|---|---|---|---|
| 1 | Mac Photos.app library | SSD `Photos/SanDisk.photoslibrary` | unknown until export | ⏳ Export pending |
| 2 | Mac mini Music/Desktop | was on Mac mini internal | 124GB + 48GB | ✅ Relocated to SSD, verified via rsync dry-run (only .DS_Store diffs) |
| 3 | SSD legacy folders | `Photos/Pictures`, `Photos/MPhotos`, `Photos/DCIM`, `Photos/iPod Photo Cache` | part of 569GB | Raw, untrusted — no action needed, already on SSD |
| 4 | NAS historical accounts | `homes/{admin,ndhome,nerav,Purvi}/Photos` | unknown | ⏳ Copy pending — all confirmed to be USER's own historical accounts, not other people |
| 5 | NAS MobileBackup | `homes/photo/MobileBackup/nerav/iPad/[years]` | unknown | ⏳ Copy pending |
| 6 | NAS MacProPhoto archive | `Family/MacProPhoto.tar.gz` | 287GB compressed | ✅ Copied to SSD staging, integrity verified (tar -tzf OK). NOT YET EXTRACTED (deferred by user choice). NAS original NOT deleted — kept as 2nd copy intentionally, this is irreplaceable (old sold Mac). |
| 7 | iPad Möbius Sync | `Sync/photo_org/01_MyPhotosVideos` | 86,942 items | ⏳ Export pending |
| 8 | Samsung phone | Camera + app folders | ~38GB | ⏳ Fresh export pending (never exported yet) |
| 9 | Samsung tablet | DCIM/Camera etc. | ~118GB used total (not all photos) | ⏳ Fresh export pending — REPLACES stale IDrive export (see #10) |
| 10 | Samsung tablet — STALE export | SSD `IDrive Downloads/SM-X210` | 103GB (64GB video + 39GB photos) | ⚠ Confirmed STALE (Aug 2025 export). Do not trust as current state. Superseded by #9 once #9 done. Do not delete until #9 confirmed complete. |
| 11 | **iPhone — NEWLY DISCOVERED, missing from original inventory** | TBD | 512GB used, active daily phone | ⏳ NOT YET STARTED — needs full export plan (see To-Do below) |

### Consolidation Checklist (copy-only, verify-before-trust at every step)

```
[ ] 1. Mac mini — Photos.app library export (unmodified originals)
[x] 2. Mac mini — Music/Desktop relocated + verified
[x] 3. SSD existing folders — acknowledged, no action needed
[ ] 4. NAS — copy 4x historical account Photos folders
[ ] 5. NAS — copy MobileBackup/nerav/iPad folder
[x] 6. NAS — MacProPhoto.tar.gz copied to SSD (staying compressed for now)
[ ] 7. iPad — export Möbius Sync 01_MyPhotosVideos folder
[ ] 8. Samsung phone — fresh export
[ ] 9. Samsung tablet — fresh export (supersedes stale IDrive copy)
[ ] 10. iPhone — NEEDS A PLAN (see below) — full photo/video export
[ ] 11. Final verification — du -sh summary of all consolidated sources
```

### iPhone — To Be Planned
- [ ] Determine export method (likely: Image Capture / Photos.app import via cable, OR if iPhone photos already sync to the same Photos library as the SanDisk.photoslibrary via iCloud — NEEDS CHECKING, this could mean iPhone photos are ALREADY partially captured in source #1)
- [ ] Check: does this iPhone use iCloud Photos sync? If yes, may overlap heavily with Mac's Photos library — check before assuming it's 512GB of entirely new material
- [ ] Get export count/size once method is confirmed, add to inventory table above

---

## Stage 5: Backup — NOT STARTED
(Will need to account for: encrypted folders for sensitive docs, Code/ git-remote strategy, 3-2-1 design, external HDD rotation)

## Stage 6: Automation — NOT STARTED

## Stage 7: Migration Plan — NOT STARTED

## Stage 8: Maintenance — NOT STARTED
(Will need: scheduled rmlint/czkawka runs, screenshot review policy, device-backup pruning policy)

---

## Standing Rules (apply throughout, all stages)

1. **Nothing gets deleted from a source until the destination copy is verified** (checksum or rsync dry-run showing zero diff).
2. **No prior scripts are trusted** — anything found that was previously written/run on any device is treated as unverified, full stop. Their *outputs* are raw material, not organized data.
3. **No auto-delete in any tool, ever.** Manual review mode only. Quarantine before permanent deletion.
4. **Compressed archives don't get deleted until extracted AND verified.**
5. **When in doubt about whether something is the only copy of something irreplaceable, assume it is, until proven otherwise.**

---

## Session Log

### 2026-06-19/20
- Completed environment inventory across Mac mini, NAS, SSD, phone, tablet, iPad
- Discovered Mac mini at 98% disk capacity — resolved via Music/Desktop relocation to SSD
- Discovered NAS multi-account history (all confirmed to be user's own old accounts)
- Discovered 287GB MacProPhoto.tar.gz (old sold Mac's photo library) — verified intact, copied to SSD, extraction deferred
- Discovered "mobs sync" = Möbius Sync app on iPad, contains 86,942-item photo folder with untrusted delete scripts
- Decided: discard all prior organization/dedup script attempts found on SSD and iPad — treat outputs as raw material only
- Confirmed IDrive for Mac is dormant (one Aug 2025 snapshot), not active cloud backup
- **Discovered iPhone was missing from entire inventory** — active daily phone, 512GB used, not yet planned for
- Decided on Gemini 2 (MacPaw) for photo dedup review pass, confirmed local-only processing, monthly plan acceptable for one-time heavy use then cancel
- Created this plan.md for Git tracking going forward

---

## Next Action
Plan the iPhone export method (check iCloud Photos sync status first — may significantly change the "512GB" number), then continue consolidation checklist items 4, 5, 7, 8, 9 in any order.
