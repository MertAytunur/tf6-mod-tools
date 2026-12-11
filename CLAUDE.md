# Tag Force 6 mod – project rules

Personal mod of Yu-Gi-Oh! 5D's Tag Force 6 (PSP, Japan, ULJM05940, **English fan-translated image**) for PPSSPP.
The original ISO `D:\PSP\Yu-Gi-Oh! 5D's - Tag Force 6 (Japan).iso` is never modified. Sister project: `D:\PSP\TF3_mod`
(same engine; its `research/binary_notes.md` is the best guide to where things probably are here).

1. **Changelog.** After every change to decks, tools or game files, add an entry to `CHANGELOG.md` (newest first, dated):
   what changed, why (quote the owner's request), and whether it was tested.
2. **Binary documentation.** Every finding about the game's code or data (addresses, structures, file formats, opcodes,
   limits, crash causes) is written into `research/binary_notes.md` in the same session, in the matching section, with
   its status (confirmed / read / guess). Update or delete entries that turn out to be wrong, and keep the
   "Open questions" list current. The changelog records when and why; the notes record what is where.
   Read `research/binary_notes.md` before starting any reverse-engineering or patching work.
   When a TF3 finding is carried over, re-check it in TF6 before marking it anything but "guess": addresses all differ.
3. **Two ISOs.** `TF6_mod_stable.iso` (`python tools\build.py`, black-and-white icon) only gets changes the owner has
   confirmed in play. New or risky changes go to `TF6_mod_test.iso` (`--test`, purple/amber icon) first (`TEST_FEATURES`).
4. **Memory limit.** Anything that makes a RAM-resident game file bigger (story script above all) must be tested by the
   owner on a story-ending duel with a save before it goes to stable (lesson from TF3, binary notes section 2 there).
5. **Owner's decks.** Decks 000–002 (the starting decks) are the owner's; never auto-edit them (owner, 2026-12-11).
6. **Git.** Commit only when asked, and push to `origin` (public: github.com/MertAytunur/tf6-mod-tools) after every
   commit. The repo is public: check new files for personal data before committing. No git identity is configured: use
   `-c user.name="TF6 mod" -c user.email="tf6mod@localhost"`.
7. **Shell.** Use `python -I`. In Git Bash, write multi-line Python that contains backslashes through the Write tool or a
   raw string. Set `MSYS_NO_PATHCONV=1` when passing arguments that start with `/` (Git Bash turns `/SYSDIR/` into a
   Windows path).
