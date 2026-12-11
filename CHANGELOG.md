# Tag Force 6 mod – changelog

All changes to the mod (tools, decks, game files) are recorded here, newest first.
The original ISO is never modified.

## 2026-12-11

### Build script, deck editor, git
- Owner answered "yes yes yes" to: start with the build script, deck editor and decks; leave the starting decks
  (000–002) alone; make a public git repository like the TF3 one.
- `tools/build.py`: packs `decks/*.txt` into the deck archive in `EBOOT.BIN` and writes `TF6_mod_stable.iso`
  (black-and-white icon) or, with `--test`, `TF6_mod_test.iso` (purple/amber icon). The EBOOT is written over the
  original's sectors (same size). With no deck changed the archive is left byte-for-byte as shipped (checked: output
  EBOOT identical to the original). When a deck changes, the archive is repacked, which keeps the English patch's shared
  pointer (`recipe_name_e` -> `recipe_name_j`) and drops ~20 KB of unused bytes: ~12 KB free for bigger decks.
  Test-only fallback `blank_names` empties the French/German/Italian/Spanish deck-name tables if that is still not
  enough. Deck checks: main 40–60, extra and side up to 15. Tested off-line with a temporary edit to deck 003 (only that
  entry changed, rest of the EBOOT identical) and a full stable ISO build (EBOOT in the ISO matches). **Not run in
  PPSSPP yet**; the stable ISO built today has no deck changes, only the recoloured icon.
- `tools/ehp.py`: `pack()` options `dedup` and `alias`; `roundtrip` detects shared pointers.
- Deck editor ported from TF3 (`Deck Editor.bat`, http://127.0.0.1:8736 so it can run next to the TF3 one):
  extra-deck rules include TF6's Synchro Tuners, Dark Synchros and the patch's Xyz monsters; Xyz filter and colour;
  limits shown from the game's built-in list (`tools/banlist_ids.json`, from EBOOT 0x6C830). The banlist editor is not
  ported (needs TF6's download-list format). Server endpoints tested; page not tried in a browser by me.
- `tools/extract_art.py`: 64×64 card pictures from `card/cardm_j.cip` (all 5,392) into `card_art/`; `tools/dxt.py` decoder.
- `tools/make_card_text.py` -> `tools/card_text.json` (effect text, dictionary expanded).
- 132 of the game's NPC decks already break the built-in list (as shipped).

### Project set up
- Owner: "can you check this project we will do the same for tf6" (meaning the TF3 mod in `D:\PSP\TF3_mod`).
- Workspace `D:\PSP\TF6_mod` with `CLAUDE.md` (project rules carried over from TF3), this changelog and
  `research/binary_notes.md`.
- `filelist.txt`: listing of the ISO (2,366 files). `extracted/`: EBOOT, PARAM.SFO, all `gmodule` modules, `deck/`,
  `duelsys/`, `script/`, `shop/`, `database/limitlist.ehp`; `extracted/unpacked/cardinfo_jpn/`.
- Found: the ISO is the English fan translation (English text in the `_j` files, decrypted `EBOOT.BIN`, `BOOT.BIN`
  zeroed). Patches will go into `EBOOT.BIN` rather than `BOOT.BIN`.
- Tools copied from TF3: `ehp`, `isols`, `isoextract`, `mips`, `prxlink`, `gim`, `isopatch`, `isoicon`, `tfdeck`, `cardtext`.
  Changed for TF6: `ehp.pack()` keeps the archive's header tag (0 in archives rebuilt by the English patch, `'NOT '`
  elsewhere); `prxlink` reads each file's segment offset (0xC0 / 0x98 / 0xA0) instead of TF3's fixed 0x54.
  New for TF6: `cards.py` (reads `cardinfo_jpn`), `export_decks.py` (deck archive at EBOOT 0x14EEE0).
- Exported the 497 NPC decks to `decks/` and `decks_original/`, plus `deck_index.tsv` and `card_list.tsv` (5,392 cards).
  No game file changed; no ISO built yet.
