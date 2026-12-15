# Neon Breach

**Play it online: https://nexus-ygk.github.io/w8eyzzz-browser-game/**

A neon cyber-arcade browser game by **w8eyzzz**. Defend the core from incoming malware packets, worms and rootkit bosses. Current version: **v1.0.0** (see [CHANGELOG.md](CHANGELOG.md)).

## Play
- Online: open the link above.
- Offline: download **Source code (zip)** from the [latest release](https://github.com/nexus-ygk/w8eyzzz-browser-game/releases/latest), unzip it and open `index.html` in any browser.

## Controls
- Move: ← → or A / D (or mouse / touch)
- Shoot: Space, or hold mouse button / touch
- Pause: P
- Sound on/off: M (remembered)
- Start / restart: Enter or the button

## Gameplay
- Packets (blue squares): 10 points, 1 hit
- Worms (pink hexagons): 50 points, 3 hits, bounce sideways
- ROOTKIT boss: arrives every 3rd level, sweeps side to side and fires red data shards; worth 250 points per tier
- Overclock (yellow orb): triple shot for a few seconds
- Patch (green orb with a +): restores 1 integrity
- Every 500 points raises the level and the speed
- Lose 3 integrity (threats reaching the red core line, collisions, boss shots) and it's game over
- Best score is saved in your browser

## Roadmap
- Online leaderboard for the Higanbana CS2 clan
- More enemy types

Built with plain HTML5 Canvas, JavaScript and WebAudio. No dependencies, no build step.
