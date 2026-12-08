# Lightsmith plugins

The plugin catalog for Lightsmith. The Plugins page in Lightsmith reads `catalog.json` from this repository and
installs a plugin only after every file matches the size and SHA-256 listed for it.

| Plugin | Version | What it is |
|---|---|---|
| Games | 1.0.0 | Word, number and board games with the assistant |
| Adventure | 1.0.0 | A tabletop role-playing game with the assistant as game master |
| Journey | 1.0.0 | A tile-map role-playing game (save, trophies and land preview in Lightsmith for now) |
| TACCO for Star Citizen | 0.3.0 | Preview: cockpit callouts from the running game's telemetry, with recording and replay |
| Everyday | 1.0.0 | Today card, focus timer, spending sheet with CSV export, and a weekly digest |
| Email automations | 1.0.0 | Ready-made routines: inbox brief, sender alerts, bills log, requests to to-dos |
| Calendar automations | 1.0.0 | Ready-made routines: today's agenda, the week ahead, meeting prep |
| Office automations | 1.0.0 | Ready-made routines: Word to PDF, document summaries, weekly spreadsheet report |
| File automations | 1.0.0 | Ready-made routines: weekly tidy, new-file log, new-file note |
| Web automations | 1.0.0 | Ready-made routines: price watch, daily news brief, page change log |

Plugins carry data and settings, not code: each page file names a view that Lightsmith draws itself. The
automation plugins carry routines in Lightsmith's routine format; adding one puts it in Routines switched off until you
approve it.

## Changing a plugin

The source of these files is `pages/plugins/catalog/` in the Lightsmith repository. Change them there, run
`cargo run -p lightsmith-page-plugins --bin lightsmith-make-catalog`, and copy the folder here. Lightsmith's tests
check that `catalog.json` matches every file.

## Credits

TACCO adapts some ideas from ShipBit's open-source voice-assistant core (GPL-3.0); its telemetry layout follows the
sc-telemetry project's notes.

## Licence

GPL-3.0 (see `LICENSE`).
