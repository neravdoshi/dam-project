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

### Methodology (decided)
- Sequence: Checksum exact match → Metadata match → Perceptual hash → AI similarity (optional, scoped to clusters only)
- **Hard rule: nothing auto-deletes, ever.** Everything flagged goes to quarantine first.
- Quarantine hold: 30 days (exact matches), 60 days (everything else) before permanent deletion
- Tools: Gemini 2 (MacPaw, $4.95/mo, confirmed local-only processing) for photo review pass; rmlint/fdupes (free) for general file dedup; manual review mode only, NEVER "Smart Clean" auto-apply
- Compute runs from Mac mini (M4), not NAS (NAS CPU too weak — Realtek RTD1296)
- Estimated runtime: 8-12 hrs for checksum+metadata+perceptual hash pass on ~80-100k photos. AI similarity (if used) is a separate scoped pass, not full-library pairwise (avoids multi-day runtime).
- Checkpoint/resume: results logged to SQLite as processed, skip-if-already-processed on resume (not yet built — TODO)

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
