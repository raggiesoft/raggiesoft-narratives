# Parked Story Crossroads Archive, Baseline Linear Story-Arc Ledgers & Future "What If?" Notes (`lore/parked-crossroads/`)

**Updated Date:** December 17, 2026  
**Architectural Status:** **Linear Mainline Novels Restored (`katie`, `luna-leo`, `jack-sarah`, `rachel`) • Purpose-Built Story Crossroads Active (`cedar-run`, `waystation`, `alex-chloe`, `nichole`)**

---

## 1. Playbook: Four Lessons Learned From Bolted-On Crossroads Builds

Unbolting the first-pass Story Crossroads trees from `books/rachel` and `books/luna-leo` (alongside `books/katie` and `books/jack-sarah`) sets up a clean foundation so we can publish self-contained **RaggieSoft Backstage `"What If?"` dossiers** *and* be 100% ready if we ever build a future Crossroads edition without repeating the mistakes of half-baked bolted-on builds:

1. **Lock & Record the Baseline Linear Story Arc FIRST (`ORIGINAL-LINEAR-STORY-ARC.md` + `default_path` + Unstamped Covers — Enforced by `paige.php`):**
   - **BEFORE** bolting Story Crossroads onto ANY existing linear novel, write down and commit `lore/parked-crossroads/<slug>/ORIGINAL-LINEAR-STORY-ARC.md` (recording the pre-Crossroads Git commit hash, episode/chapter/part revert layout, and exact linear plot beats per chapter), verify unstamped `2:3` and `OG` covers in `~/Developer/ai-staging/cover-backups/<slug>-{2x3,og}-unstamped.jpg` (automated in `./raggiesoft-deployment-tools/stamp-crossroads-cover.py`), **AND** preserve the unbroken original route via top-level `"default_path": { "label": "Original Storyline", "description": "...", "choices": { ... } }` in `books/<slug>/crossroads.json`.
   - Doing both guarantees we can cleanly revert to the linear novel anytime *and* gives readers a marked Default Path ("Original Storyline") on the Story Map (`paige.php` fatally enforces that any Crossroads novel with `ORIGINAL-LINEAR-STORY-ARC.md` declares `default_path` and vice versa).
2. **Plant Organic "Unpulled Ripcords" — NEVER Warp Characterization or Relocate Canonical Trunk Scenes:**
   - The cleanest hooks for `"What If?"` dossiers (or future Crossroads splits) are **organic unpulled ripcords** that already belong in the linear novel: Jessica leaving the `5'7"` Coded Hoodie tripwire in Dec 2004 that Michael types and clears unused in Dec 2005 (`books/rachel/e014/c003–c004`), or Stella teaching Leo the *0*-operator collect TTY drill on Tuesday morning (`books/luna-leo/e012/c003/p003.md`).
   - **NEVER** relocate or gut an emotional trunk scene just to manufacture a split (such as moving Wednesday morning's Kent hair-washing bath to Tuesday night before *Stille Nacht*), and **NEVER** stack 6–8 cascading micro-splits inside one weekend (`books/luna-leo` Sibling Weekend) that force protective characters like Stella to repeatedly hush, appease, or scold Luna out of character just to push the mainline forward.
3. **Match Reconvergence Architecture to Divergence Scale (Zero 10-Episode `@if-path` Patchworks):**
   - **Diamond Reconvergences (`rejoin_part` + `@if-path`)** work cleanly *only* when branches share the same core life status after rejoining (such as *Cedar Run*'s seasonal shelter/craft diamonds or *Nichole*'s Rhode Island housing/app diamonds).
   - When an early choice fundamentally alters a decade of life (e.g., *Rachel* never having a 2001 custody split or never losing Ashley, or *Luna & Leo* never going to Kent so there is no forensic interview or `$8,745` lawsuit), forcing it to `rejoin_part` into 10 episodes of trauma-recovery chapters via dozens of `@if-path` band-aids breaks both timelines. Life-altering divergences must either live as **standalone Backstage `"What If?"` dossiers** or run to **dedicated coequal regional life horizons** (like *Nichole* Splits 1–3) without rejoining incompatible downstream chapters.
4. **Zero Mid-Beat Cliffhanger Cuts & Strict Single-Canonical-Truth Isolation:**
   - Keep linear chapters whole rather than slicing a single 3-minute beat into artificial `p001` ("thumb hovering between Send and Clear") + `p002` ("pressed Clear") fragments, and across every branch or `"What If?"` dossier treat the active timeline strictly as the **only canonical truth** without winking at or contrasting against other routes.

---

## 2. Historical Precedent: Why `/books/alex-chloe` Reads Similarly to `/books/luna-leo`

In Ocean View Archives history, turning a *"What If?"* into a standalone story has deep roots:
- ***Beyond Words* (`/books/alex-chloe`) originally began as a *"What If?"* spin-off of *Luna & Leo* (`/books/luna-leo`).**
- In the earliest draft of `/books/luna-leo`, **Olivia** never came back into **Leo's** life, and `/books/alex-chloe` was created to explore *"What if Olivia returned?"*
- Over time, both projects grew into full, distinct, standalone narratives of their own (with Olivia later returning in mainline `/books/luna-leo` as well).

---

## 3. Archived Crossroads Manuscripts & Baseline Linear Ledgers in This Folder (`lore/parked-crossroads/`)

All authored Crossroads manifests (`crossroads.json`), branch manuscripts (`paths/`), bolted-on trunk variations, and `ORIGINAL-LINEAR-STORY-ARC.md` ledgers are preserved verbatim here:

### A. *The Rachel Narrative* (`lore/parked-crossroads/rachel/`)
- **Authoritative Linear Story-Arc Ledger:** [`rachel/ORIGINAL-LINEAR-STORY-ARC.md`](./rachel/ORIGINAL-LINEAR-STORY-ARC.md) (`b5b115f8` baseline + restored linear `e014/c003` Thanksgiving/December 2004 flight ultimatum, `e014/c004` Christmas 2005 Middletown/Newport RI, `e015/c005–c006` *Stille Nacht* & Wednesday morning bath, `e015/c007` 6-part *Morning Hell*, and `e017/c006` Christmas 2006).
- **Parked 7-Split / 14-Option Crossroads Tree (`rachel/crossroads.json`, `rachel/paths/`, & `rachel/bolted-trunk-scenes/`):**
  - `delaney-custody-clause-2001` (`keep-siblings-together-2001`), `roper-phone-number-2004` (`decline-delores-roper-2004`), `portsmouth-thanksgiving-2004` (`pull-rank-thanksgiving-2004`), `portsmouth-christmas-flight-2004` (`one-way-christmas-flight-2004`), `middletown-christmas-2005` (`coded-hoodie-christmas-2005`), `kent-bathroom-2006` (`bathroom-showerhead-plan`), and `kent-station-delores-pitch-2006` (`board-train-with-jessica-2006` / `fold-to-delores-pitch-2006`).
- **Published Standalone Backstage `"What If?"` Dossier:** [`backstage/books/rachel/building-35-perimeter-alert-and-the-kent-extraction.md`](../../backstage/books/rachel/building-35-perimeter-alert-and-the-kent-extraction.md)
- **Additional Saved Brainstorm Concepts for Future `"What If?"` Dossiers:**
  1. *Tom Steps Up & Goes Back to School Like Ellen (`April 21, 2000`, `e006/c001/p002.md` "The Mirror")* — Tom earns his `HSE/GED` at the Coastal Adult Learning Center and continues to `CCHR` alongside Ellen so the 2001 divorce never happens.
  2. *Admitting Dr. Evans's 1995 Base Camp Non-Separation File Into the Initial 2001 Divorce Decree (`Va. Code § 20-124.3(4)`)* — Family court rules from Day One that splitting Bug & Bear is clinically contraindicated.
  3. *Michael & Rachel Erupt at Both Parents & Try to Run Away to Jessica's `NPU` Dorm (`Room 114`) in September 2001* — Colliding with university residence-hall prohibitions on housing unemancipated minors overnight and forcing emergency legal advocacy.

### B. *Luna & Leo* & *Jack & Sarah* (`lore/parked-crossroads/luna-leo/` & `lore/parked-crossroads/jack-sarah/`)
- **Authoritative Linear Story-Arc Ledger:** [`luna-leo/ORIGINAL-LINEAR-STORY-ARC.md`](./luna-leo/ORIGINAL-LINEAR-STORY-ARC.md) (`82d5501e` linear plotline + **Clarissa / Darlene / Maureen Pritchard** rename, 30 scene illustrations, `e013/c001–c002` chronological Thanksgiving/Black Friday placement, and `e017–e018` Iron Point, RI).
- **Parked Dec 2026 12-Split / 25-Option Crossroads Tree:** `luna-leo/december-2026-12split/{crossroads.json,paths/,bolted-trunk-scenes/}` (`graduation-npu-decision-2003`, `king-street-track-4-2003`, `cchr-clarissa-tutoring-2003`, 7 nested October 2003 Sibling Weekend splits, `nashville-terminal-tty-2003`, and `colby-travel-plaza-2003`).
- **Parked Nov 2026 Single-Split Prototype & Paired *Jack & Sarah* Knock-On Archive:** `luna-leo/paths/luna-throws-clarissa-out/` (`sibling-weekend-2003`) & `jack-sarah/paths/after-sibling-weekend-throwout/` (`clarissa-porter-history`, 22 Parts).
- **Published Standalone Backstage `"What If?"` Dossier:** [`backstage/books/luna-leo/what-if-luna-threw-clarissa-out-during-sibling-weekend.md`](../../backstage/books/luna-leo/what-if-luna-threw-clarissa-out-during-sibling-weekend.md)

### C. *Katie & Nathaniel* (`lore/parked-crossroads/katie/`)
- **`paths/brittany-respects-no-company/` (`new-years-rule-2002`, Dec 31, 2002 — 6 Parts)** -> Published Backstage dossier: [`backstage/books/katie/what-if-brittany-respected-no-company-new-years-2002.md`](../../backstage/books/katie/what-if-brittany-respected-no-company-new-years-2002.md)
- **`paths/accept-heather-virginia/` (`pavilion-apology-2003`, Jun 14, 2003 — 8 Parts)** -> Published Backstage dossier: [`backstage/books/katie/what-if-virginia-domicile-unbroken-trust-and-both-rescues.md`](../../backstage/books/katie/what-if-virginia-domicile-unbroken-trust-and-both-rescues.md) *(Remember the permanent Wesley-Respect Guardrail: Nate and Katie NEVER coldly reject Heather and roll away from Wesley.)*
- **Unbuilt Brainstorm Note:** *January 6, 2003 Upstairs Locker Variant* — Heather holds her ground against Tyler's lie in Homeroom 212 / Upstairs B-Wing.

---

## 4. Active Story Crossroads Editions (`books/*/crossroads.json`)

The four active mortal-Earth Story Crossroads novels (`cedar-run`, `waystation`, `alex-chloe`, `nichole`) plus *Orchard Light* (`orchard-light`, Great Beyond border-shelf edition) are documented in **`/Users/michael/Developer/llms/llms-story-crossroads-slugs.txt`**.
- **Baseline Linear Story-Arc Ledgers Recorded for Active Bolted-On Crossroads Novels (`default_path` Enforced):**
  - [`alex-chloe/ORIGINAL-LINEAR-STORY-ARC.md`](./alex-chloe/ORIGINAL-LINEAR-STORY-ARC.md) (`0d1f4b0f` / `24699e37^` pre-Crossroads baseline + unstamped covers in `~/Developer/ai-staging/cover-backups/alex-chloe-{2x3,og}-unstamped.jpg` + `default_path` in `books/alex-chloe/crossroads.json`).
  - [`nichole/ORIGINAL-LINEAR-STORY-ARC.md`](./nichole/ORIGINAL-LINEAR-STORY-ARC.md) (`aa3ad46e` / `48c470e0^` pre-Crossroads baseline + unstamped covers in `~/Developer/ai-staging/cover-backups/nichole-{2x3,og}-unstamped.jpg` + `default_path` in `books/nichole/crossroads.json`).
