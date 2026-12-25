# Number World Tabbed Layout Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the single long page with three bottom-tab screens (Look, Build, Play) and faster ways to change the number.

**Architecture:** Everything lives in the inline `<style>` and `<script>` of `index.html` (`script.js` and `styles.css` are unused stubs; leave them alone). The existing sections are moved into three `.tab-panel` sections. A tab bar toggles which panel is visible. Existing ids and functions (`render`, `go`, `goNext`, `goPrev`, `initTapGame`, `startQuiz`, modal helpers) keep working; new code is small additions.

**Tech Stack:** Plain HTML/CSS/JS, no build step.

**Spec:** `docs/superpowers/specs/2026-12-25-tabbed-layout-design.md`

## Global Constraints

- No framework, no build step, no new dependencies; stays in `index.html`.
- Calm look: no flashing, bouncing, or noisy tab animations.
- Tab buttons are about 64px tall (touch targets) with an icon and a short word: `👀 Look`, `🧱 Build`, `🎮 Play`.
- ⭐ stars badge and ⚙️ settings stay at the top.
- Keep the double-tap-zoom fix (the `touchend` handler and `touch-action: manipulation`).
- Number range stays 0–10,000.
- App always opens on Look; the last tab is not remembered.
- Swipe left/right changes the number on the Look tab only.

## Review Focus

1. Number edges: `−10` at 5 goes to 0 and `+10` at 9995 goes to 10000, never outside 0–10,000 (Task 3).
2. Empty or junk "Go to number" input: a blank field must not jump to 0 (today `Number('')` is 0); non-numeric input changes nothing; 99999 clamps to 10000 (Task 3).
3. Pressing Escape or ✕ closes the new Go-to modal and restores page scrolling (`document.body.style.overflow`) (Task 3).
4. Switching tabs mid tap-game keeps the tap count (Task 1).
5. Reaching a milestone (for example 10) from the Build tab still shows `#milestoneOverlay` (Task 2).
6. Swiping on Build or Play must not change the number (Task 4).

## How to verify (no test framework exists)

There are no tests in this repo and adding a framework is out of scope. Each task has checks written as Playwright code; run them with the `runPlaywrightCode` tool (load it through tool search if needed). Serve the repo first and stop it at the end:

```bash
cd /Users/christacata/Projects/Apps/number-world && python3 -m http.server 8080
```

Every check starts with this shared setup (viewport is a phone, 390x844, touch enabled):

```js
// openApp(page): skip the advocacy splash and wait for the app splash to finish
await page.addInitScript(() => { sessionStorage.setItem('nw.advSeen', '1'); localStorage.clear(); });
await page.goto('http://localhost:8080/index.html');
await page.waitForSelector('#splash.hide', { state: 'attached' });
```

---

### Task 1: Tab shell

**Files:**
- Modify: `index.html` (markup, inline CSS, inline JS)

**Interfaces:**
- Produces: `showTab(name: 'look' | 'build' | 'play'): void` and `let currentTab: string` (initially `'look'`), used by Task 4. Panels `#tab-look`, `#tab-build`, `#tab-play` (class `tab-panel`, visible one also has class `active`). Tab buttons `#tabLook`, `#tabBuild`, `#tabPlay` inside `<nav id="tabBar" role="tablist">`, each with `data-tab` and `aria-selected`.
- Consumes: nothing.

- [ ] **Step 1: Write the failing check**

```js
// after openApp(page)
const active = () => page.$$eval('.tab-panel.active', els => els.map(e => e.id));
expect(await active()).toEqual(['tab-look']);
expect(await page.isVisible('#bigNum')).toBe(true);
expect(await page.isVisible('#nbTower')).toBe(false);
await page.click('#tabBuild');
expect(await active()).toEqual(['tab-build']);
expect(await page.isVisible('#nbTower')).toBe(true);
expect(await page.isVisible('#bigNum')).toBe(false);
// tap-game state survives a tab switch
await page.click('#tabPlay');
await page.click('#tapBtn');                       // number is 1, so this completes the game
expect(await page.textContent('#tapCount')).toBe('1');
await page.click('#tabLook');
await page.click('#tabPlay');
expect(await page.textContent('#tapCount')).toBe('1');
```

- [ ] **Step 2: Run it to verify it fails**

Expected: FAIL, `#tabBuild` not found.

- [ ] **Step 3: Move the markup into three panels and add the tab bar**
  - Look panel (`#tab-look`): `<h1>`, `.subtitle`, `#modeBadge`, `.picker`, `#wordDisplay`, `#readBanner`, `.count-bar-wrap`.
  - Build panel (`#tab-build`): `.blocks-section`, `.cards`.
  - Play panel (`#tab-play`): `#tapGame`.
  - Leave splash, advocacy, `#starsBadge`, `#milestoneOverlay`, `.top-controls`, and both modals outside the panels.
  - Add `<nav id="tabBar">` as the last child before the modals.

- [ ] **Step 4: Add the CSS**
  - `.tab-panel { display: none; width: 100%; flex-direction: column; align-items: center; padding-top: 56px; }` and `.tab-panel.active { display: flex; }` (the top padding clears the fixed stars and settings controls).
  - `#tabBar`: `position: fixed; bottom: 0; left: 0; right: 0; z-index: 150;` three equal buttons, `min-height: 64px`, `padding-bottom: env(safe-area-inset-bottom)`, background `var(--card)`.
  - Selected tab uses `border-top: 4px solid var(--tab-accent, #FFD700)`; no animation beyond the existing 0.2s color transition.
  - Raise `body` bottom padding to 96px so content clears the bar.

- [ ] **Step 5: Implement `showTab(name)` in the inline script**, next to the other UI helpers (before `// ── Init ──`). It toggles `.active` on panels, sets `aria-selected` on tab buttons, updates `currentTab`, and calls `window.scrollTo(0, 0)`. Wire the three tab buttons' click events. Do not call `render` or `initTapGame` here.

- [ ] **Step 6: Run the check to verify it passes**
  Expected: PASS, including the tap count staying `'1'` after Look and back.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "Split page into Look, Build and Play tabs"
```

---

### Task 2: Number strip on Build and Play

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: `goNext(): void`, `goPrev(): void`, `render(n)` from existing code; `colorFor(n: number): string`.
- Produces: `.num-strip` element at the top of `#tab-build` and `#tab-play`, each with `.num-strip-prev`, `.num-strip-value`, `.num-strip-next`; `updateNumStrips(n: number): void` called from `render`. `render` also sets `--tab-accent` on `#tabBar` to `colorFor(n)`.

- [ ] **Step 1: Write the failing check**

```js
await page.click('#tabBuild');
expect(await page.textContent('#tab-build .num-strip-value')).toBe('1');
await page.click('#tab-build .num-strip-next');
expect(await page.textContent('#tab-build .num-strip-value')).toBe('2');
expect(await page.$eval('.tab-panel.active', e => e.id)).toBe('tab-build');
await page.click('#tabPlay');
expect(await page.textContent('#tab-play .num-strip-value')).toBe('2');
await page.click('#tab-play .num-strip-prev');
expect(await page.textContent('#tab-play .num-strip-value')).toBe('1');
await page.click('#tabLook');
expect(await page.textContent('#bigNum')).toBe('1');

// Review focus 5: milestone from Build
await page.evaluate(() => go(9));
await page.click('#tabBuild');
await page.click('#tab-build .num-strip-next');
await page.waitForSelector('#milestoneOverlay.show', { timeout: 4000 });
```

- [ ] **Step 2: Run it to verify it fails** (expected: `.num-strip-value` not found)

- [ ] **Step 3: Add the strip markup** (`◀`, number, `▶`; reuse the look of `.arrow-btn` but smaller, at least 48px) to the top of Build and Play, with CSS in the inline style.

- [ ] **Step 4: Implement `updateNumStrips(n: number): void`** in `index.html`: sets text of every `.num-strip-value` to `n` and its color to `colorFor(n)`. Call it from `render(n)`, and set `--tab-accent` there too. Bind every `.num-strip-prev` to `goPrev()` and `.num-strip-next` to `goNext()`.

- [ ] **Step 5: Run the check to verify it passes**

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "Add number strip to Build and Play tabs"
```

---

### Task 3: Faster number changes (−10, +10, Go to number)

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: `go(n: number): void`, `clampInt(v, min, max, fallback): number`, `openModal(name)`, `closeModal(name)`, `modals` object, `settingsEls`, `syncSettingsUI()`.
- Produces: buttons `#minus10Btn`, `#plus10Btn`, `#gotoBtn` in the Look panel under the picker; modal `#gotoModal` registered as `modals.goto`.

- [ ] **Step 1: Write the failing checks**

```js
await page.evaluate(() => go(5));
await page.click('#minus10Btn');
expect(await page.textContent('#bigNum')).toBe('0');
await page.evaluate(() => go(9995));
await page.click('#plus10Btn');
expect(await page.textContent('#bigNum')).toBe('10000');
await page.click('#minus10Btn');
expect(await page.textContent('#bigNum')).toBe('9990');

await page.click('#gotoBtn');
expect(await page.isVisible('#gotoModal')).toBe(true);
await page.fill('#jumpInput', '');
await page.click('#jumpGo');                                  // blank: stays put
expect(await page.textContent('#bigNum')).toBe('9990');
expect(await page.isVisible('#gotoModal')).toBe(true);        // blank jump leaves the box open
await page.fill('#jumpInput', '99999');
await page.click('#jumpGo');                                  // clamps
expect(await page.textContent('#bigNum')).toBe('10000');
await page.click('#gotoBtn');                                 // box closed after the jump; reopen
await page.fill('#jumpInput', '42');
await page.click('#jumpGo');
expect(await page.textContent('#bigNum')).toBe('42');
expect(await page.isVisible('#gotoModal')).toBe(false);       // closes after a successful jump
await page.click('#gotoBtn');
await page.keyboard.press('Escape');
expect(await page.isVisible('#gotoModal')).toBe(false);
expect(await page.evaluate(() => document.body.style.overflow)).toBe('');
// Settings no longer has the jump field
await page.click('#settingsBtn');
expect(await page.isVisible('#settingsModal #jumpInput')).toBe(false);
```

- [ ] **Step 2: Run it to verify it fails** (expected: `#minus10Btn` not found)

- [ ] **Step 3: Add the Look-panel buttons** `−10`, `🔢`, `+10` in one row under `.picker` (64px tall, same calm styling), and `#gotoModal`, a copy of the settings modal structure with title `🔢 Go to number` and `data-close="goto"`.

- [ ] **Step 4: Move the "Jump to number" `.field` block** (`#jumpInput`, `#jumpGo`, `#jumpSlider`) from the Settings modal into `#gotoModal`. Keep the ids so `settingsEls` and `syncSettingsUI` keep working unchanged.

- [ ] **Step 5: Register the modal.** Add `goto: document.getElementById('gotoModal')` to `modals`, extend the `data-close` handler and the `Escape` handler to close it, and make `#gotoBtn` call `syncSettingsUI()` then `openModal('goto')`.

- [ ] **Step 6: Implement the buttons and the blank-input rule.**
  - `#minus10Btn` / `#plus10Btn` call `go(clampInt(current ∓ 10, 0, 10000, current))`.
  - In the existing `jumpGo` click handler, return without calling `go` when `jumpInput.value.trim() === ''`; otherwise jump as today, then `closeModal('goto')`.
  - Leave the `jumpInput` `change` and `jumpSlider` handlers as they are, but they must not close the modal.

- [ ] **Step 7: Run the checks to verify they pass**

- [ ] **Step 8: Commit**

```bash
git add index.html
git commit -m "Add +/-10 buttons and a Go to number box"
```

---

### Task 4: Play tab Quiz button and swipe on Look only

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: `startQuiz(): void`, `currentTab` and `showTab` from Task 1.
- Produces: `#playQuizBtn` in `#tab-play`.

- [ ] **Step 1: Write the failing checks**

```js
await page.click('#tabPlay');
await page.click('#playQuizBtn');
expect(await page.isVisible('#quizModal')).toBe(true);
await page.keyboard.press('Escape');

// Swipe helper: dispatch touchstart, touchmove, touchend on document
const swipe = (dx) => page.evaluate((dx) => {
  const t = (type, x) => document.dispatchEvent(new TouchEvent(type, {
    touches: type === 'touchend' ? [] : [new Touch({ identifier: 1, target: document.body, clientX: x, clientY: 300 })],
    changedTouches: [new Touch({ identifier: 1, target: document.body, clientX: x, clientY: 300 })],
    bubbles: true, cancelable: true }));
  t('touchstart', 200); t('touchmove', 200 + dx); t('touchend', 200 + dx);
}, dx);

await page.evaluate(() => go(5));
await page.click('#tabBuild');
await swipe(-120);
expect(await page.textContent('#tab-build .num-strip-value')).toBe('5');   // no change off Look
await page.click('#tabLook');
await swipe(-120);
expect(await page.textContent('#bigNum')).toBe('6');                       // changes on Look
```

- [ ] **Step 2: Run it to verify it fails** (expected: `#playQuizBtn` not found)

- [ ] **Step 3: Add `#playQuizBtn`** to the Play panel under the tap game: a large `🎲 Quiz` button (at least 64px tall) that calls `startQuiz()`. Keep the existing 🎲 in the top controls.

- [ ] **Step 4: In `setupSwipe`'s `touchend` handler,** return early unless `currentTab === 'look'`.

- [ ] **Step 5: Run the checks to verify they pass**

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "Add Quiz button on Play and limit swipe to Look"
```

---

### Task 5: Phone-fit pass and regression check

**Files:**
- Modify: `index.html` (CSS only, if needed)

- [ ] **Step 1: Write the check.** On a 390x844 viewport, for each tab with the number at 1, 23, and 100, record `document.documentElement.scrollHeight - innerHeight`. Also assert that on Look, `#bigNum`, `#prevBtn`, `#nextBtn`, and `#tabBar` are all inside the viewport (`boundingBox` fully within 0–844) without scrolling. Look may scroll a little on small phones; Build and Play are expected to need little or none at 1 and 23. Also, `tabBar` buttons are at least 64px tall.

- [ ] **Step 2: Run it.** If Look's number or ◀ ▶ are off-screen, tighten Look's spacing (smaller `.subtitle` margin, smaller `h1`, `.word-display`, and `.read-banner` gaps) until they fit.

- [ ] **Step 3: Regression pass.** Check that these still work: speaking on number change (call `go(7)`, no errors in the console), tapping a block, tapping a count-track box, quiz start → answer → close, settings Reset, Back to ZERO, reload opens on Look, and no console errors during all of this.

- [ ] **Step 4: Stop the server** and make sure `git status` shows only intended changes.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "Tighten Look layout for phones"
```

(Skip the commit if Step 2 needed no changes.)
