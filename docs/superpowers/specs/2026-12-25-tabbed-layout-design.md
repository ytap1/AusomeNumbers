# Number World: tabbed layout (design)

## Intent and why
A 6–8 year old gets frustrated with the single long page: the ◀ ▶ buttons scroll out of view, the block tower gets very tall, and reaching a far number takes many taps. Split the page into three short screens with a bottom tab bar so nothing needs scrolling to find the controls.

## Goals
- Each tab fits on one phone screen with little or no scrolling.
- The child can always change the number without scrolling.
- Reaching a distant number takes a few taps, not dozens.
- Keep the calm, sensory-friendly look and all existing features.

## Non-goals
- No new games, levels, or rewards (separate brainstorm).
- No change to speech, spelling, colors, stars, milestones, or quiz rules.
- No framework or build step; stays plain HTML/CSS/JS in `index.html`.

## Anti-goals
- Flashing, bouncing, or noisy tab animations.
- Hiding the number controls behind menus.

## Constraints
- Existing element ids and JS (`render`, `go`, `initTapGame`, quiz code) keep working; this is mostly moving markup.
- Tabs must work with touch (large targets, about 64px tall) and keep the double-tap-zoom fix.
- Swipe left/right to change number currently works on the whole page; limit it to the Look tab so it can't fire while playing.

## Approaches considered
- **A. Bottom tab bar (chosen):** one job per screen, always-visible navigation, mostly markup moves.
- **B. Home menu with picture tiles:** feels like a game, but adds a tap to switch activities and a child can get lost.
- **C. Pinned number bar on the long page:** smallest change, but the page stays long.

## Design (the parts decided)
Three tabs at the bottom: 👀 Look, 🧱 Build, 🎮 Play. ⭐ stars and ⚙️ settings stay at the top.

- **Look:** big number, spelled word, read-along banner, ◀ ▶.
- **Build:** block tower, even/odd, before/after, double.
- **Play:** tap game, and a big 🎲 Quiz button that opens the existing quiz modal.
- **Number strip on Build and Play:** a slim `◀ 23 ▶` row at the top so the number can change without leaving the tab.
- **Faster number changes (my call):** add −10 / +10 buttons on Look, and a visible 🔢 button that opens a small "Go to number" box using the existing jump input. Settings keeps step size, quiz difficulty, and reset.
- The last-used tab is not remembered; the app opens on Look.

## Left to the builder (my calls, easy to change)
- Where the count track goes (suggest the bottom of Look as one scrolling row).
- Tab icon and label sizes, and the selected-tab color (suggest the current number's color).
- Whether Look still scrolls a little on small phones; acceptable if the number and ◀ ▶ stay visible.
