# The Wager

A strategic take on Snakes and Ladders for adults. Bet tokens, set traps, plan your dice and talk your way up a 100-square board. Made for 4–6 players around one shared tablet or laptop (the app accepts 2–6).

**Play:** https://nicholaszanns.github.io/the-wager-german-A1/

## Goal

Be the first to reach square 100 or beyond. Tokens don't score.

## Each turn

Everyone starts with 5 tokens and a saved "pocket die".

1. **Gate (optional):** pay 2 tokens to set a trap on an empty task square (2–93). One gate per player.
2. **Roll:** move by the new roll or your pocket die. The one you don't use is your next pocket die.
3. **Adjust (optional):** pay 1 token to move one more or one less.
4. **Act** on the square you land on.

With no tokens, do a free task at the start of your turn to earn 2.

## Squares

| Square | What happens |
|---|---|
| Task (yellow) | Stake 1–3 tokens, then do the task. Others may bet 1 token on whether you succeed. |
| Swap, Free gate, Steal (purple) | Swap pocket dice, place or move a gate for free, or take a rival's token. |
| Bank bonus (blue) | Collect 2 tokens. |
| Ladder (green or orange) | Pay the toll to climb, or stay. |
| Snake (red) | Pay the bribe to stay, or slide down. |
| Blank | Nothing happens. |

**Tasks:** Estimate (guess a figure), Rapid list (name five in 20 seconds), Persuade (45-second pitch) and Story (true, with a follow-up question).

**Big ladders (orange):** after paying, name five on a topic chosen by the next player. If you fail, they must name five on the same topic. If they can, you stay and lose the toll. If they can't, you climb.

**Gates:** land on a rival's gate and you either pay them 3 tokens, then play the square as usual, or go back 6.

## Controls

- Tap or click to play.
- On a keyboard: **Enter** presses the highlighted button, **arrow keys** move the highlight, **Esc** closes a window or cancels a gate purchase.
- **Undo** reverses a mistake. Progress is saved on the device.

## Install on an iPad

Open the link in Safari, tap **Share → Add to Home Screen**, then open it once while online. After that it works offline.

## Editing the prompts

There are 120 prompts in `prompts.js`, mixing general knowledge and linguistics. ◆ marks the more serious ones. Keep each line's quotes and comma, or the game may not load.

## Files

| File | Purpose |
|---|---|
| `index.html` | Page layout and styles |
| `game.js` | Board and rules |
| `prompts.js` | Task prompts |
| `sw.js` | Offline support |
| `manifest.webmanifest`, `icon.png` | Home screen name and icon |
