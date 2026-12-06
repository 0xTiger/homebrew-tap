# 0xTiger's Homebrew tap

Homebrew formulae for [0xTiger](https://github.com/0xTiger)'s projects.

## museum-file-explorer

Walk through your filesystem as a 3D library: folders are rooms, files are
books. See [museum-file-explorer](https://github.com/0xTiger/museum-file-explorer).

```bash
brew install 0xTiger/tap/museum-file-explorer
```

Works on macOS (Apple Silicon and Intel) and on Linux (x86_64 and ARM64).
Update with `brew upgrade museum-file-explorer`.

On Linux it needs a Vulkan driver, which most desktop distributions install
by default (on Debian/Ubuntu: `mesa-vulkan-drivers`).

## How this tap is updated

The formulae in `Formula/` are written by each project's release workflow
when a version is tagged, so edits made here by hand are overwritten on the
next release.
