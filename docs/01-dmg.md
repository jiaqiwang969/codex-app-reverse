# Disk Image (Codex.dmg)

## Quick Facts
- File: `Codex.dmg`
- Image format: UDZO (zlib-compressed, read-only), not encrypted
- Mounted volume (observed): `/Volumes/Codex Installer 1`

## Top-Level Contents (Mounted Volume)
`/Volumes/Codex Installer 1/`
- `Codex.app` (Electron desktop app bundle)
- `Applications` (symlink to `/Applications` for drag-install UX)

## How To Reproduce (Mount + Inspect)
```bash
# Inspect image metadata
hdiutil imageinfo Codex.dmg

# Mount read-only without Finder
hdiutil attach -nobrowse -readonly Codex.dmg

# List contents
ls -la '/Volumes/Codex Installer 1'
```

