# Tag Force 6 (ULJM05940, English patch) – binary notes

Reference for everything reverse-engineered so far. `CHANGELOG.md` says *when and why* something was found or changed;
this file says *what is where*. **Rule: every new finding about the game's code or data goes in here in the same
session it is made** (see `CLAUDE.md`). The TF3 notes (`D:\PSP\TF3_mod\research\binary_notes.md`) describe the same
engine; treat anything taken from there as a guess until checked here.

Status words: **confirmed** = seen working in play by the owner or byte-verified; **read** = taken from disassembly,
not exercised; **guess** = inferred.

## 1. Conventions

| Thing | Value |
|---|---|
| Game | Yu-Gi-Oh! 5D's Tag Force 6, Japan, ULJM05940, disc version 1.01, PARAM.SFO title "Yu-Gi-Oh! 5D's Tag Force 6" |
| Image | English fan translation: English text sits in the Japanese (`_j`, `_J`) files; `EBOOT.BIN` is a plain, decrypted ELF (confirmed, byte-checked) |
| Main executable | `PSP_GAME/SYSDIR/EBOOT.BIN` (plain ELF, type 0xFFA0 PRX, module `modehsys`, 1,873,277 bytes, LBA 137). `BOOT.BIN` (LBA 16503, same size) is all zeros. So unlike TF3, patches go into `EBOOT.BIN` itself (confirmed) |
| Addresses | "vaddr" = file offset − first segment offset. **The offset differs per file**: EBOOT 0xC0, modules 0x98 or 0xA0 (`tools/prxlink.py` `seg_off()` reads it from the program header). Addresses below are file offsets unless marked vaddr |
| Modules | 25 `USRDIR/gmodule/rel_*.prx` (CamelCase names: `rel_Story`, `rel_Shop`, `rel_DuelMgr`, `rel_LimitList`, `rel_Deck` …). Each imports the `libehsys_rel` table (EBOOT exports 1,570 functions) – read |
| Archives | EHP as in TF3: `'EHP\x03'`, u32 size, tag, u32 count, (name ptr, data ptr) pairs, names + u32 size, data aligned 16. Tag is `'NOT '` normally but **0 in archives the English patch rebuilt** (seen in 4 of 12 extracted, e.g. `cardinfo_jpn.ehp`, `limitlist.ehp`). `tools/ehp.py` keeps the tag: every extracted archive round-trips byte-identical (confirmed) |
| Update data | `SYSDIR/UPDATE/` holds a firmware updater (EBOOT 5.5 MB, DATA.BIN 26 MB) – not game data |

## 2. Memory limits

- Not measured. TF3 crashed when saving after a story-ending duel once its story script grew by +263 KB (+21 KB was
  fine). TF6's `script/story_scr_b.ehp` is 1,318,528 bytes (`EveB.bin` 1,218,860 + `EveBI.bin` 99,572) – guess: same rule
  applies.

## 3. Save data and player state

- Nothing found yet.

## 4. NPC decks and characters

- **Deck archive** (confirmed): EHP inside `EBOOT.BIN` at file 0x14EEE0, 149,936 bytes, `RCP000.ydc`–`RCP496.ydc`
  (497 decks) + `recipe_name_{e,f,g,i,j,s}.bin`. As shipped it has only 10 spare bytes after the last file, **but**:
  - `recipe_name_e.bin` (12,216 bytes) and `recipe_name_j.bin` (20,902) have the **same data pointer** (archive +0x19860):
    the English patch pointed `e` at the English `j` table. So the game shows English deck names whether it reads `e` or
    `j` (which one it reads is unknown; the language letters are the string `jegfis` at EBOOT file 0x6D57F, next to
    `packname_strtbl_%c.bin` – guess: index = language setting).
  - 20,918 bytes at archive +0x1C81A are referenced by no entry (a leftover name table).
  - Repacking with `ehp.pack(..., alias={'recipe_name_e.bin': 'recipe_name_j.bin'})` gives the same entries in
    137,712 bytes: **~12 KB free for bigger decks** (≈ 6,000 cards). Verified: all 503 entries read back identical and the
    pointer stays shared. Not yet run in the game.
  - `recipe_name_f/g/i/s.bin` (≈ 49 KB) are separate tables (other languages); blanking them is the fallback in the test
    build (`blank_names`), unconfirmed. Never blank `e` or `j`.
  - 28 groups of byte-identical decks exist (e.g. RCP047–050); the original stores each copy separately.
  - `tools/build.py` leaves the archive bytes untouched when no deck changed (unchanged build = original EBOOT, confirmed).
- `.ydc` format identical to TF3 (confirmed by parsing all 497: every id is a known card, no trailing bytes): 8-byte
  header, then u16 count + u16 ids for main, extra, side. `tools/export_decks.py` → `decks/`, `decks_original/`,
  `deck_index.tsv`, `card_list.tsv`.
- **Character deck table** (read, from data shape): EBOOT file 0x19B0A0 (vaddr 0x19AFE0), 122 × (u32 char id, u32 first
  recipe, u32 deck count, u32 0), char ids 1–122, sorted, ends with 0xFF fill. Char 1 = 3 decks (RCP000–002, the
  starting decks), char 49 = 14 decks (RCP191–204), every other char 4 (one per deck level, guess). Covers all 497.
- Other embedded EHPs in EBOOT: 0x83D10 `chr_name_*.bin` (a sorted list of 728 name/title strings, not indexed by char
  id) + `TnId.bin` / `TnIndex.bin` / `TnText.bin`; 0x9A2E0 UI GIMs; 0xB2410 `packname_strtbl_*.bin`; 0x173890
  `sysmsg_*.bin`.

## 5. Cards

- `duelsys/cardinfo_jpn.ehp` (English text in the `_J` files): `CARD_Prop.bin` 8 bytes per card, same layout as TF3
  (id in bits 0–13 of the first u32) – confirmed for ids. 5,392 cards, ids 3459–9839. Also `CARD_Name_J`, `CARD_Indx_J`,
  `CARD_Desc_J` + `CARD_Huff_J` + `DICT_J` (Huffman + dictionary as TF3; `tools/cardtext.py` decodes it – confirmed),
  `CARD_Genre`, `CARD_IntID`, `CARD_Pass`, `CARD_Sort_J`, `CARD_SamePict_J`, `CARD_Top_J`, `DLG_*`; `duelsys/CARD_Link.bin`.
- Card names include post-TF6 cards (Xyz monsters such as Steelswarm Roach, a deck called "Original Xyz Summon"):
  the patch evidently adds or renames cards. How Xyz cards behave in this engine is unknown.
- Card kinds (`CARD_Prop` second u32 bits 0–5), new against TF3: 0x27 Synchro Tuner (3), 0x29 Dark Tuner (7),
  0x2B Dark Synchro (7), 0x2D / 0x2F Xyz (1 / 24; the patch's additions, level field = rank). Extra-deck kinds:
  0x05 0x07 0x23 0x25 0x27 0x2B 0x2D 0x2F (`build.EXTRA_KINDS`). Tokens 0x15 (81). Confirmed by name lookup.
- **Art** (`.cip` header as TF3: u32 0x10 = header size 0xCAE8, 0x14 first id 3459, 0x18 last id 9839, 0x1C table offset
  0x30, 0x20 sectors per entry; table = 8 bytes per id, u32 sector, bit 31 = pointer to a list of alternates):
  - `cardm_j.cip`: 1 sector per entry, raw 64×64 PSP DXT1 (2,048 bytes, no GIM header) = picture of the **whole card**.
    Used by `tools/extract_art.py` → `card_art/` (5,392, none missing). Confirmed visually.
  - `cardh_j.cip`: 2 sectors, GIM with a 128×64 DXT1 texture: an atlas of artwork + name-bar pieces (layout unknown).
  - `cardj_j.cip`: 52 sectors per entry, high-entropy data (compressed or encrypted; large card picture – guess).
  - PSP DXT1 block = u32 indices **then** the two RGB565 colours (`tools/dxt.py`; confirmed visually).

## 6. Forbidden / Limited lists

- **Built-in list** (read, from data shape): EBOOT file 0x6C830, 140 × (u16 card id, u16 limit), ended by 0xFFFFFFFF.
  53 forbidden, 69 limited, 18 semi-limited (Goyo Guardian and Dark Strike Fighter forbidden). Dumped to
  `tools/banlist_ids.json`. 132 of the 497 NPC decks break it (NPC decks were not checked in TF3 either).
- `database/limitlist.ehp` holds only UI (GIMs, `strTbl_*.bin`); module `rel_LimitList.prx`. Download-file support
  (`.YGL` in TF3) not located yet.

## 7. Packs and shop

- `shop/all_j.ehp` (graphics), `rel_Shop.prx`; pack names in EBOOT 0xB2410. Pack table not located yet.

## 8. Story script

- `script/story_scr_b.ehp` = `EveB.bin` + `EveBI.bin`, as in TF3 (format not checked). Text: `story_scr_j.ehp`
  (`EveIj`, `EveLj`, `SysMsgIj`, `SysMsgLj`). Also `story_stage.ehp`, `story_talk.ehp`, `clearpic.ehp`.

## 9. Duel result and DP reward

- Module `rel_DuelMgr.prx` (TF3: `rel_duel_mgr`). Not examined.

## 10. Other

- Game icon: `PSP_GAME/ICON0.PNG`, `PIC1.PNG` (recolouring tool `tools/isoicon.py` copied from TF3, untested here).
- `tools/isopatch.py` (relocate / replace files in the ISO) copied from TF3, untested here.

## 11. Open questions

- Character id → name mapping (TF3 had `char_ids.json`); how `chr_name` / `Tn*` tables are indexed.
- Which language's recipe-name table the game reads (`e` or `j`; both hold the English names).
- Whether a repacked deck archive works in game (first deck edit will tell).
- Locations of: save base / DP, built-in limit list, pack table, shop unlock logic, duel DP reward, story opcode table.
- What the English patch changed beyond text (Xyz cards?), and whether it relocated anything.
