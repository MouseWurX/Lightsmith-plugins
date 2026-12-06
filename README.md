# Lightsmith plugins

The plugin catalog for Lightsmith. The Plugins page in Lightsmith reads `catalog.json` from this repository and
installs a plugin only after every file matches the size and SHA-256 listed for it.

| Plugin | Version | What it is |
|---|---|---|
| Games | 1.0.0 | Word, number and board games with the assistant |
| Adventure | 1.0.0 | A tabletop role-playing game with the assistant as game master |
| Journey | 1.0.0 | A tile-map role-playing game (save, trophies and land preview in Lightsmith for now) |
| TACCO for Star Citizen | 0.3.1 | Preview: cockpit callouts from the running game's telemetry, with recording and replay; names the game for Gaming mode |
| Alt Codes | 1.0.0 | Find any character by name or code; on Windows, type any character anywhere by its code |

Plugins carry data and settings, not code: each page file names a view that Lightsmith draws itself.

## Changing a plugin

The source of these files is `pages/plugins/catalog/` in the Lightsmith repository. Change them there, run
`cargo run -p lightsmith-page-plugins --bin lightsmith-make-catalog`, and copy the folder here. Lightsmith's tests
check that `catalog.json` matches every file.

## Credits

TACCO adapts some ideas from ShipBit's open-source voice-assistant core (GPL-3.0); its telemetry layout follows the
sc-telemetry project's notes. Alt Codes' character names come from the Unicode Character Database (Unicode License v3).

## Licence

GPL-3.0 (see `LICENSE`).
