# 🏁 Sudoku Race

Race your friends to finish the same sudoku puzzle first.

**Play:** https://viriolo.github.io/sudoku-race/

## How it works

1. Open the page, type your name and a race code (for example `friday`).
2. Press **Copy invite link** and send it to your friends — the link fills in the code for them.
3. When everyone's in, anyone presses **Start race**. Everyone gets the same puzzle after a 3‑2‑1 countdown.
4. The scoreboard shows everyone's progress live. First to solve it wins 🥇.

Choose **Easy**, **Medium** or **Hard** before starting. Every puzzle has exactly one solution.

## Under the hood

- One file: `index.html` — plain HTML, CSS and JavaScript, no build step.
- **Puzzles** are made in the browser: fill a random complete grid by backtracking, then remove
  numbers one at a time, keeping each removal only if the puzzle still has exactly one solution.
- **Same puzzle for everyone:** only a random *seed* number is shared. Each browser feeds it to the
  same seeded random-number generator (mulberry32), so they all build identical puzzles.
- **Live play** uses [PeerJS](https://peerjs.com/) (WebRTC). The first person on a race code becomes
  the host; others connect to them, and the host relays everyone's progress. A heartbeat every
  3 seconds spots anyone who leaves, and if the host leaves, someone else takes over.
