# Slash Commands

Both `/wba` and `/warbandaccountant` work.

| Command | What it does |
|---|---|
| `/wba` | Toggle the main window. |
| `/wba targets` | Open Targets. |
| `/wba ledger` | Open Ledger. |
| `/wba token` | Open Token History. |
| `/wba settings` | Open Settings. |
| `/wba changelog` | Open the Changelog. |
| `/wba support` | Open Support (Discord and GitHub links). |
| `/wba tutorial` | Replay the first-run tutorial. |
| `/wba process` | Force-process transfers now. |
| `/wba weekly` | Print weekly reset and income info. |
| `/wba debuginfo` | Print region, realm, build and time diagnostics. Paste this into bug reports. |
| `/wba delete <name>` | Delete a character on your current realm from tracking. Not available for the character you are logged into. |
| `/wba resetgm` | Reset the Guild Master cache. |
| `/wba clearguild` | Clear all cached guild bank data. |
| `/wba help` | List the commands in chat. |

## Testing commands

These are not in `/wba help`. They are for testing and bug reproduction.

| Command | What it does |
|---|---|
| `/wba debugguild [1-10]` | Add fake guild banks named Debug Guild 1, 2 and so on. Defaults to 2. |
| `/wba cleardebugguild` | Remove only the fake guild banks. |
| `/wba debugupdate` | Simulate a version update to test the changelog popup. |
