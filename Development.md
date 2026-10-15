# Development

VN Shelf is an Electron app with no runtime dependencies beyond Electron itself.

```
git clone https://github.com/stagefuel/vn-shelf
cd vn-shelf
npm install
npm start
```

## Layout
- `src/core/`: plain Node, no Electron. Everything that touches saves:
  - `sync.js` (folder mode), `manifest-sync.js` and `stores.js` (Google Drive mode)
  - `paths.js` (portable paths), `limits.js` (safety rules)
  - `detect.js` (auto-detect), `snapshot.js` (finding saves while you play), `registry.js` (registry saves), `titles.js` (window titles), `hashcache.js`
  - `importer.js` (bulk import), `vndb.js`, `zip.js`, `savesio.js` (export/import)
  - `tools.js` (companion tools), `updater.js`, `launcher.js` (start and track games),
    `google-oauth.js` and `gdrive.js` (Drive)
- `src/main/`: the Electron main process and the API the UI calls.
- `src/renderer/`: the UI (no framework). Strings are written in English and translated through
  `i18n.js` / `i18n-ja.js`.

## Tests
```
npm test                                   # unit tests
node scripts/ui-smoke.js shots/            # two PCs, folder mode
node scripts/ui-smoke-drive.js shots/      # two PCs, Google Drive mode (fake Drive)
node scripts/ui-smoke-features.js shots/   # import, tags, categories, notes, tools, export, updates, Japanese
node scripts/ui-smoke-vndb.js shots/       # VNDB list sync (fake VNDB)
node scripts/ui-smoke-archive.js shots/    # archive downloads (fake server, needs 7z)
```
The UI checks need a display; on Linux use Xvfb (`Xvfb :97 &` then `DISPLAY=:97`). Set
`VNS_EXE` to a packaged `VN Shelf.exe` to test a real build. The features check needs internet
access for VNDB.

## Building
```
npm run dist:win     # Windows portable .exe + zip (also works from Linux; Wine embeds the icon)
```
Google Drive sign-in needs an OAuth client. Builds get it from `VNS_GOOGLE_CLIENT_ID` /
`VNS_GOOGLE_CLIENT_SECRET` (written to the git-ignored `src/main/oauth-config.json` by
`scripts/write-oauth-config.js`). Without them, the app builds without the Google Drive option.

## Releasing
1. Add a `## x.y.z` section to `CHANGELOG.md`.
2. Bump `version` in `package.json`.
3. Tag `vx.y.z` and push the tag.

GitHub Actions runs the tests on Windows and Linux, builds the Windows exe, and publishes the
release with that changelog section as its notes. The app's updater picks it up from there.
