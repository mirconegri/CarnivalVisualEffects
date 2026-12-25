# Contributing to Carnival Visual Effects

Contributions are welcome — especially a fix for the known rotation-timing bug in the extended version (the `animate()` time check is hardcoded to 5000 ms in both normal and debug mode; the fix must keep the 5 s debug preview, as in the README comparison table) and new self-contained patterns.

## How to contribute

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with a clear message in English.
4. Open a Pull Request describing what changed and which file version it affects.

For bugs or feature ideas, open an [Issue](https://github.com/mirconegri/CarnivalVisualEffects/issues).

## Guidelines

- Keep each file a standalone HTML page: no build step, no external dependencies, no bundler. A pattern must work by opening the file from a local HTTP server.
- Each pattern is a self-contained method in the `Visualiser` class — follow the existing pattern structure when adding one.
- Test in a browser with microphone access (serve with `python3 -m http.server 8000` — browsers block `getUserMedia` on `file://`). Check both the base and extended versions when a change touches shared logic.
- Do not commit logo image files (`image0.png`, `image1.png`, ...) — they are user-provided assets, not part of the repository, and `/image*.png` is gitignored for that reason.
