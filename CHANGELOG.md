# Changelog

## v1.0.0 (2026-12-15)
### Added
- ROOTKIT boss every 3rd level with a health bar, aimed triple shots and a big score bonus.
- Sound effects made with WebAudio (no files); `M` toggles sound and the choice is remembered.
- Green Patch power-up that restores 1 integrity.
- Hold mouse button or touch to keep firing; Enter starts or restarts.
- Red damage flash, version label, game-over summary (level reached, new best).
- Page description meta tag.
### Fixed
- Game speed depended on the screen's refresh rate (120/144 Hz screens ran twice as fast); it now uses a fixed 60 Hz step.
- Several bullets in one frame could hit an enemy that was already destroyed, giving double score.
- Keys stayed held after switching windows; the game now releases them and pauses when the tab is hidden.
- Arrow keys scrolled the page.
- Restarting could start a second game loop.

## Initial version
Packets, worms, Overclock power-up, levels, best score.
