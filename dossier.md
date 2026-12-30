# Dossier — Aurora House (curling)

**Concept.** A night match under the aurora: gold AURORA vs ice-blue FJORD on a
pebbled sheet seen from above. The first screen already shows the house, both
teams' stones and a glowing brush trail, so the game reads instantly.

**Completeness.** Title screen (vs AI / 2 players / tutorial), aiming with a
physics-true predicted-rest dotted line, power and curl meters, sliding with
sweeping (brooms, brush trail, ice spray), elastic collisions and takeouts,
hog-line and side-line rules, end scoring with real curling count, hammer
passing, blank ends, end summaries, final result and rematch. Six ends, six
stones per team per end.

**Physics.** Launch speed from power; constant ice friction; lateral curl
acceleration from spin that strengthens as the stone slows (as on real ice);
sweeping cuts friction and curl; equal-mass elastic collisions with positional
separation; stones leaving the sheet are out of play.

**AI.** Reads the house each throw: draws to the button with aim-off for curl,
guards when ahead, calls takeouts when the rival is shot stone, all with
bounded human-like error. Its sweepers sweep its stones.

**Presentation.** Canvas art generated in code: aurora ribbons, gradient ice
with pebble speckle, ringed house, shaded stones with rotating handles, score
board with end / hammer / score and remaining-stone pips, message bar, screen
shake and particles on hits. Sound is generated with WebAudio: launch, stone
clicks scaled by impact, sweeping noise, score chimes. No external assets, no
network requests; plays from `game/index.html` offline in desktop Chrome,
keyboard and mouse.

**Screenshots.** `screenshots/01-title.png` (title over the sheet),
`02-aim.png` (aiming: house, both teams, brush trail, end/hammer/score),
`03-sweep.png` (mid-slide sweeping with brooms and trail),
`04-score.png` (end summary). All are real renders of the game's own code.
