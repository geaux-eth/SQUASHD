# SQUASHD project notes

- Official line: "Stack 'em up. Don't get SQUASHD!" (same studio feel as BONKD). Name locked Dec 9, 2026.
- A falling-block game for the Nibble This arcade: each of the 7 pieces is a Nibble bent into the shape. Separate from BONKD: don't carry over BONKD's code, characters (Todd, Grumble, Booster) or mechanics unless GEAUX asks.
- Live at https://geaux-eth.github.io/SQUASHD/ (GitHub Pages, main branch, root; the repo name is SQUASHD in capitals and the address is case-sensitive). cover.png is the arcade cartridge picture (placeholder critters). index.html is the whole game; music.mp3 is the track ("Gameotoon" by SlimeyFox, royalty free).
- Full design plan: the Nibble Games project doc claude/nibbles-stacker-design.md (cast, faces, line-clear cuts, Ghost, scoring, badges, leaderboard, art direction).
- The art is still placeholder (drawn in code). Real art comes from the Nibble This studio later; never draw Nibbles from imagination.
- Inside the arcade, the machine owns pause, sound/music and controls; the game has no pause or mute buttons of its own. Pad: stick = arrows (up spins), A = Space (Drop), B = KeyZ (spin back).
- Words: "squashed" = a piece lands on a head (+25). "Zapped" = disappears in a line clear. The Ghost meter counts cleared lines with at least one head (50 to call the Ghost).
- Never say "pond" in anything we write (Franky's language); say the Nibbles leaderboard.
- NEVER send, edit or take live anything on Nibble This (send_game, edit_game, go_live, item pictures) without GEAUX's explicit permission first (GEAUX, Dec 9: it was sent as a preview without asking, before the art was ready). The game is NOT to go public until the Nibble art is done.
- When sending to the arcade: preview first, CD under "Made with" (send form), declare every badge id the code sends.
- Cheating limits (max_score, min_seconds): GEAUX said not to worry about cheaters for now (Dec 9). Leave them unset (Nibble This's defaults) unless he brings it back up.
