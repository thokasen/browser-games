# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A collection of browser-playable games — each game is a **single self-contained HTML file** with all CSS and JavaScript inline. No build step, no package manager, no dependencies. Open a file in any browser and it runs.

GitHub: https://github.com/thokasen/browser-games  
Remote: `git@github.com:thokasen/browser-games.git` (SSH)

## Running games

Open any `.html` file directly in a browser:

```bash
# Windows
Start-Process "shooter.html"   # PowerShell
start shooter.html             # bash (opens default browser)
```

There is no dev server, build command, linter, or test suite.

## Git workflow

**After every piece of work — no exceptions — commit and push so progress is never lost.**

```bash
git add <files>
git commit -m "descriptive message"
git push origin master
```

- Use bash (not PowerShell) for git — SSH auth is configured there.
- Git user: `thokasen / vaag1991@gmail.com`
- Commit messages should be specific: what changed and why, not just "update file".
- Push immediately after committing — do not batch pushes across multiple tasks.
- If a task involves several logical steps, commit at each stable checkpoint rather than once at the end.

## Architecture: shooter.html

The entire game lives in one `<script>` block, organized into clearly labelled sections with `// ── SECTION ──` banners. Reading order matches execution order.

### State machine
```
gs = 'MENU' | 'PLAYING' | 'LEVEL_COMPLETE' | 'GAME_OVER'
```
`gs` is the single source of truth. `update()` and `render()` both branch on it. `stTimer` counts seconds since the last state change (used for the level-start banner).

### Game loop
```
requestAnimationFrame(loop)
  dt = min(elapsed, 50ms) / 1000   ← capped to prevent spiral-of-death
  update(dt)
  render()
```
All movement uses `dt`-scaled values (pixels/second), not pixels/frame.

### Entity system
Entities are plain objects returned by factory functions — no classes, no prototype chains:
- `mkPlayer()` → single `player` object (null until `startGame()`)
- `mkEnemy(type, x, y)` → pushed into `enemies[]`
- `mkBullet(x, y, angle)` → pushed into `bullets[]`
- `mkPart(x, y, vx, vy, color, life, size)` → pushed into `parts[]`

Deactivation is done by setting `.active = false`; arrays are filtered once per frame at the end of `checkCols()` — never spliced mid-loop.

### Level / wave data
`LEVELS` is a static array of level descriptors. Each level has `waves[]`; each wave has `spawns[]` with `{type, count, interval}`. `buildQ(wave)` flattens a wave into a time-sorted `spawnQ` array consumed by `updSpawn()`.

Enemy stats live in `DEFS` (`basic`, `fast`, `tank`) — edit there to tune balance.

### Drawing
All sprites are procedural canvas 2D — no image files. Each enemy type has a dedicated draw block inside `drawEnemy(e)`. The player is drawn in `drawPlayer()` using `ctx.save/translate/rotate/restore` nesting. Draw order per frame:

```
drawBg → drawBullets → drawEnemy (each) → drawPlayer → drawParts
→ drawScreenFlash → drawHUD → overlay (menu/level/gameover) → drawCrosshair
```

### Audio
Procedural Web Audio API — no audio files. `tone(freq, type, dur, vol, delay)` creates one oscillator node. `SFX` object holds named sound recipes. Audio context is lazy-initialized on first user click (browser autoplay policy).

### Key constants to adjust
| Symbol | Location | Purpose |
|---|---|---|
| `W`, `H` | top of script | Canvas logical resolution |
| `LEVELS` | `// ── LEVELS ──` section | Wave counts, types, spawn intervals |
| `DEFS` | same section | Enemy HP, speed, radius, score |
| `player.speed`, `player.shootRate` | `mkPlayer()` | Player feel |
| `P` (palette) | `// ── PALETTE ──` section | All colors |
