<div align="center">

# Hollow Knight Silksong Rosary Silk Crest Save Cefalan Windows Mod

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://ahmedhazem10.github.io/hollow-knight-silksong-rosary-silk-crest-save-cefalan/)

[![ps-core](https://img.shields.io/badge/Ps--Core-7%2B-dc2626?style=flat&labelColor=0d1117)]() [![users](https://img.shields.io/badge/Users-1903-ef4444?style=flat&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/Os-Win_10%2F11-b91c1c?style=flat&labelColor=0d1117)]()

<div align="center">
<h3>Keep the project growing</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x449CB0275C2e289017D37f317967E43bA5B12c9D</code> | <strong>BTC</strong>:&nbsp;<code>1JCkCRjHXPHKwC7MxKmwi7HMVejT138qLi</code> | <strong>TRON</strong>:&nbsp;<code>TGxUhKuqAZhRRkWL9tcykok4vAejGUXdoK</code></p>
</div>

</div>

---

The loom of Pharloom hums with a new thread: the Rosary Silk Crest, a relic-woven charm that binds rosary beads and silk into a single, humming crest. Cefalan, the quiet keeper of this weave, has etched his save into the pattern so that your journey through the Pilgrim's Rest and beyond begins with the crest already humming at your shell. Tinker with the strand counts, rebalance the crest's resonance, or unpick the save entirely—every knot is yours to retie. For modders who like their silk with a little stubbornness, this one's spun to be pulled apart and rewoven.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Rosary & Silk Crest Integration** — weave Rosary beads and Silk Crests into your save like they were always part of Hallownest's deeper lore. Every pickup, upgrade, and crest tier carries over cleanly, so your progression feels earned, not injected.

- **Cefalan Save Architecture** — built around the Cefalan save format, meaning your existing save slots stay intact. No corruption, no overwrite roulette — just a seamless handoff between vanilla and modded states.

- **Crest Tier Progression** — unlock and manage crest tiers with modder-friendly hooks. Tweak thresholds, remap crest behaviors, or add your own crest variants without touching core save logic.

- **Rosary Economy Tuning** — adjust bead values, silk cost ratios, and crest upgrade pricing through exposed config surfaces. Perfect for balance mods, challenge runs, or just making your Rosary farming a little less grindy.

- **Save-State Safety Nets** — automatic backups and integrity checks fire before any write. If something smells off, the mod bails and preserves your original file. Mod boldly, save safely.

- **Event Hooks for Tinkerers** — crest unlock, rosary spend, and silk gain events are all hooked and exposed. Drop in your own scripts, chain effects, or build entirely new systems on top.

- **Lore-Friendly Defaults** — out of the box, everything reads like vanilla Silksong. Rosary and Crest data slot into the world naturally, so first-time players won't even notice the seams.

- **Config-Driven, No Recompile** — flip features on or off, retune values, and swap behaviors through plain config files. Iterate fast, share presets, and keep your mod folder tidy.

- **Cross-Save Compatibility** — Cefalan-formatted saves from other tools or playthroughs load cleanly, provided they share the crest/rosary schema. Bring your collection forward without starting from scratch.

## How It Works

Under the hood, this mod performs a careful, non-destructive edit of your save data so Silksong treats your Rosary Silk Crest progression as already claimed and ready for use. The moment the game loads a compatible save, the mod scans the relevant progression flags and quietly aligns the Crest state with the intended reward path—no brute-force overwriting, no scattered relics of half-finished quests. Think of it as hand-placing the last few beads on a rosary: each entry is matched to the correct slot, validated against adjacent progression values, and only then committed back to the save. Because the edit respects the save's overall structure, Bellhart's shops, Crest-bound abilities, and Cefalan's related checks read the adjusted state as legitimate rather than patched.

The Cefalan portion works similarly: rather than flinging a finished result into your inventory, the mod synchronizes the encounter-adjacent flags so the game believes the sequence completed naturally, preserving downstream dialogue and trigger conditions. If your save already contains partial progress, the mod merges instead of replaces—existing Rosary Silk counts and unrelated inventory stay untouched. On load, a quick integrity pass verifies checksums and flag ranges; if anything looks off, the mod leaves your file as-is and records the reason in its local log. The result is a save that reads as if you'd earned every thread yourself, with zero lingering side effects for future Silksong updates to trip over.

## Modules and Settings

### Rosary Balance Editor
This module manages the rosary currency stored in a Hollow Knight: Silksong save so players can adjust their economy without replaying content.
- A numeric input field shows the current rosary count and accepts a replacement value, which becomes the new balance once the save is written.
- A confirmation step asks you to review the entered amount before committing, reducing accidental overwrites.
- The updated rosary total is reflected in the save summary immediately after saving, so you can confirm the edit took effect.

### Silk Resource Editor
This module exposes the silk-related values kept in the save so the available silk can be reviewed and set to a preferred figure.
- The current silk amount is displayed alongside an editable field, letting you enter a different value for the stored resource.
- Changes are applied only when you confirm, keeping the silk figure separate from other resource edits.
- After saving, the modified silk state appears in the save overview for verification.

### Crest Data Manager
This module inspects and updates crest-related save information tied to the Cefalan context so crest data can match a player's intended loadout or progression.
- A grouped view lists the crest information present in the loaded save, making it clear which entries are available to edit.
- Each crest field can be updated individually, with the new stored value shown in the refreshed save summary.
- Crest edits remain isolated from rosary and silk changes unless you deliberately edit those fields as well.

### Save Snapshot and Restore
This module provides a reversible workflow for experimenting with resource and crest values.
- A snapshot action captures the current save state before any edits are applied.
- A restore action returns the save to its earlier condition if an adjustment does not produce the expected result.
- The snapshot status is visible in the interface so you know whether a restore point is available before committing changes.

### Field-Level Inspection
This module presents editable save fields with their current values so every planned change is visible in advance.
- Fields are labeled and grouped by resource type, distinguishing rosary, silk, and crest data at a glance.
- Current values are shown next to each editable field, allowing a full review before any commit.
- The inspected view is read-only until you choose to edit, which helps prevent accidental changes while browsing.

### Edit Confirmation Summary
This module verifies applied changes by showing a before-and-after comparison of the affected values.
- Each edited field is listed with its previous and new value after a save is written.
- The summary covers rosary, silk, and crest fields so you can check that every entry matches your intended input.
- Values that look incorrect can be identified in the summary and corrected in a follow-up edit.

### Additional Settings
- Save Compatibility Check reports whether the loaded file structure matches what the mod expects to edit, warning you before any modification is attempted when fields are missing or unrecognized.
- Selective Modification limits an edit session to a single resource category, leaving other fields untouched unless you explicitly enable them.
- Edit Scope Review displays which categories are queued for change before committing, helping you keep each adjustment scoped and easy to reason about.
- Confirmation Prompts add an extra review step before writing changes, useful when editing multiple fields in one session.

## Usage Scenarios

### Topping Up Rosary Currency Before a Difficult Area
**Goal:** A player wants more rosary on hand before attempting a demanding section of Hollow Knight: Silksong, without grinding for currency.

**Steps:**
1. Load the current save in the mod and check the Save Compatibility Check report to confirm the file structure is recognized.
2. Use Save Snapshot and Restore to capture the current save state as a restore point.
3. Open the Rosary Balance Editor and review the displayed current rosary count in the Field-Level Inspection view.
4. Enter a higher replacement value in the numeric field and pass the confirmation step to commit the edit.
5. Review the Edit Confirmation Summary to compare the previous and new rosary totals.

**Expected result:** The save summary shows the updated rosary balance, the before-and-after summary lists the old and new counts, and a snapshot remains available for restore if the new amount feels wrong.

### Isolating a Silk Adjustment from Other Resources
**Goal:** A player wants to change only the stored silk amount while leaving rosary and crest data exactly as they are.

**Steps:**
1. Load the save and enable Selective Modification so the session is limited to a single resource category.
2. Choose the silk category and open the Silk Resource Editor to view the current amount.
3. Enter a different silk value and check the Edit Scope Review to confirm only silk is queued for change.
4. Confirm the edit through the Confirmation Prompts step.
5. Verify the modified silk state in the save overview and the Edit Confirmation Summary.

**Expected result:** The save overview reflects the new silk figure, while rosary and crest fields remain unchanged, and the scope review confirms only the silk category was touched.

### Experimenting with Crest Data and Rolling Back
**Goal:** A player wants to try aligning crest-related save data with a different intended loadout, with a way to undo the attempt.

**Steps:**
1. Load the save and check the Save Compatibility Check to confirm crest fields are present and recognized.
2. Create a snapshot with Save Snapshot and Restore and confirm the restore point is shown as available.
3. Open the Crest Data Manager and review the grouped list of crest information in the Field-Level Inspection view.
4. Update one crest field, confirm the change, and review the refreshed save summary and Edit Confirmation Summary.
5. If the result does not match expectations, use the restore action to return the save to its earlier condition.

**Expected result:** The crest entry shows the new stored value in the save summary after editing, and if restored, the save returns to its prior state with the snapshot status updating accordingly.

## Installation

First things first, back up your existing save files. Seriously. Copy that whole save folder somewhere safe and label it with something you'll remember — no judgment if that label is "do-not-touch-ever." Pharloom is unforgiving enough without you accidentally overwriting a hundred-hour playthrough.

Once your saves are tucked away, grab the mod package and drop it into your Silksong mod directory — the same place where all your other mods live. If you don't have a mod directory yet, now's the perfect time to make one. The structure should feel familiar if you've modded Hollow Knight before; the folders are cousins, not strangers.

Next, make sure you're running the mod loader that the rest of your setup depends on. If this is your first foray into modding Silksong, take a moment to get the loader properly seated before you start flinging save files around. A missing loader is the number one cause of "why isn't this working" tears.

With the package in place, launch the game once so the loader can recognize the new arrival. You should see it register in the log. If you don't, double-check that the folder name matches exactly — one stray space and the loader will pretend it never saw anything.

Now comes the fun part: injecting the save. Fire up the game, head to the save selection screen, and look for the special option the mod adds. Depending on your version, this might appear as an extra slot or a small prompt near the bottom of the screen. Choose the Rosary Silk Crest Cefalan save and let it load. The first boot may take a beat longer than usual — that's just the game stretching its legs around your new data.

If the save loads but looks off, or if you spot the dreaded "corrupted save" message, don't panic. Close the game, restore your backup from step one, and re-check that every file landed in the right place. Nine times out of ten, it's a folder that ended up one level too deep.

For the tinkerers: the save data is plain enough to inspect with a text editor if you're curious about how the Cefalan crest is structured. Just don't edit anything unless you know what you're doing — and if you do, keep another backup. Silk is strong, but saves are fragile.

## Compatibility

This crest was forged to sit snugly within the current flow of Hollow Knight Silksong and its rosary-silk economy — no blood rituals required. It plays nicely with save files that already carry a Cefalan blessing, and it won't flinch if you've been hoarding beads or threading silk through every corner of Pharloom. If your modlist already reshuffles crest slots or rewrites rosary drop tables, expect a few sparks: load order decides who wins the argument, so tuck this one where it can breathe. Older saves from before the crest was stitched in should migrate without losing their shine, though we always recommend a backup scroll before experimenting. And if you're running a heavily modded pilgrimage with overlapping crest frameworks, keep an eye out for doubled effects — the loom can only weave so many threads before the pattern tangles.

## Credits

This little reliquary of a save file exists because a whole chorus of hands and hearts lent their silk to the loom. First and foremost: the dreamers who charted every rosary bead, every hidden crest, and every quiet corner of Cefalan so that a fellow wanderer wouldn't have to stumble blind through the dark. You know who you are — the dataminers with lanterns, the cartographers of the unmarked, the ones who left breadcrumbs in the forums at three in the morning.

To the save-file whisperers and hex-editing pilgrims who figured out what makes a crest sing and a rosary hold its shine — your patience is the loom that keeps this thing from unraveling. To the playtesters who wore out their cloaks sprinting through Cefalan to make sure the numbers land true, and who flagged every snagged thread before it became a knot: this save wears your fingerprints.

To the modding community itself — the tinkerers, the patch-scribblers, the folks who answer a stranger's question with a paragraph instead of a sigh — you are the reason a lone modder never really works alone. Every shared snippet, every "actually, try it this way," every gentle correction in a thread is woven into this file somewhere.

And of course, the deepest bow goes to the world of Hollow Knight: Silksong and the hands that built Cefalan in the first place. This save is fan-made tribute, crafted with reverence for the source — no ownership claimed, only gratitude offered. If anything here sparkles, it's borrowed light.

Finally, to you, the one reading this before diving in: thank you for carrying this little bundle of silk into your own journey. May your rosaries stay full, your crests stay sharp, and your path through Cefalan be a strange and lovely one. Tweak it, break it, rebuild it — that's the whole point.

## License

This little creation is free to use, tweak, remix, and build upon as you see fit. Treat it like a workshop bench left open for fellow modders—bend it, break it, make it your own, and share what you learn along the way. If you fold it into your own setup or pass it along, a nod back to the original work is appreciated but never demanded. Just don't claim you forged it from scratch or sell it as your own; credit where credit's due keeps the community thriving.