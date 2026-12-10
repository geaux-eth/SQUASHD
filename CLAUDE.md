# SQUASHD project notes

- Official line: "Keep stacking. Don't get SQUASHD!" (GEAUX, Dec 10; replaces "Stack 'em up..."; same studio feel as BONKD). Name locked Dec 9, 2026.
- A falling-block game for the Nibble This arcade: each of the 7 pieces is a Nibble bent into the shape. Separate from BONKD: don't carry over BONKD's code, characters (Todd, Grumble, Booster) or mechanics unless GEAUX asks.
- Live at https://geaux-eth.github.io/SQUASHD/ (GitHub Pages, main branch, root; the repo name is SQUASHD in capitals and the address is case-sensitive). cover.png is the arcade cartridge picture (SQUASHD! logo over Sea Foam N pattern, GEAUX Dec 10). index.html is the whole game; music.mp3 is the track ("Gameotoon" by SlimeyFox, royalty free).
- Full design plan: the Nibble Games project doc claude/nibbles-stacker-design.md (cast, faces, line-clear cuts, Ghost, scoring, badges, leaderboard, art direction).
- The art is the real Nibble art (art/), from ChatGPT sheets GEAUX makes; never draw Nibbles from imagination. Nothing that isn't final art may ever show: PLAY stays "LOADING…" until every picture and font has loaded (trk() wraps every new Image).
- Fonts: Frankys for big text (numbers, buttons, titles), Lilita One (embedded as LilitaE) for small labels.
- Noggins (GEAUX, Dec 10) = Nibbles whose head is zapped by a line clear, +25 each ("NOGGIN!" / "NOGGINS! ×2"); landing on a head only squashes the face, it does not score. The code still says squishes.
- Inside the arcade, the machine owns pause, sound/music and controls; the game has no pause or mute buttons of its own. Pad: stick = arrows (up spins), A = Space (Drop), B = KeyZ (spin back).
- The Ghost power-up is called "the Bandit" to players (GEAUX, Dec 10): "Bandit next!", "Bandit combo!", "Bandit combos" on the end card. Ghost #3415's animation frames are art/ghost/{float,ready,boo,poof}0-5.webp (cut from his 4 sheets; _o = outlined, for the meter).
- Words: "squashed" = a piece lands on a head (face reaction only). "Zapped" = disappears in a line clear. The Ghost meter counts cleared lines with at least one head (25 to call the Ghost; GEAUX halved it from 50 on Dec 10).
- Never say "pond" in anything we write (Franky's language); say the Nibbles leaderboard.
- NEVER send, edit or take live anything on Nibble This (send_game, edit_game, go_live, item pictures) without GEAUX's explicit permission first (GEAUX, Dec 9: it was sent as a preview without asking, before the art was ready). The game is NOT to go public until the Nibble art is done.
- When sending to the arcade: preview first, declare every badge id the code sends. No "Made with" credit: GEAUX made SQUASHD himself (Dec 10). CD is only credited as the holder of Raccoon #5707, the S piece.
- Cheating limits (max_score, min_seconds): GEAUX said not to worry about cheaters for now (Dec 9). Leave them unset (Nibble This's defaults) unless he brings it back up.
- Touch tuck (Dec 10): a downward drag ignores sideways drift, but a deliberate sideways push (about a cell) switches to sliding, and a piece resting on the stack waits 1 s to lock while the finger is down. Only a quick flick hard-drops.
- No landing preview (GEAUX, Dec 10: too much on screen): the falling piece is the only piece drawn; the Bandit keeps his dashed 3x3 reach box.
- Badges (GEAUX, Dec 10), only these six: head-hunter "Head Hunter" (10,000 noggins lifetime), all-clear "All Clear" (empty the floor), genius "Genius" (the Bandit empties the floor: his BOO or his combo), level-20 "XX" (Roman numerals for 20, GEAUX Dec 10), level-50 "Elite", millionaire "Millionaire" (1,000,000 points in a run). Levels now go past 20 (top speed stays at level 20). Art: wolf head for Head Hunter, a Bandit picture for Genius, the other four from a ChatGPT sheet.
