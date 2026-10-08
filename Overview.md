# Overview

![Overview](images/01-Overview.png)

The Overview is the dashboard. Open it with `/wba`.

## Cards

| Card | What it shows |
|---|---|
| Warband Bank | Current Warband Bank balance. |
| Gold in Bags | Gold currently held by the character you are logged into. |
| This Week | Net Warband Bank income since the weekly reset. |
| WoW Token | Current Token price and Token affordability (below). |

Below the cards:

- **Guild Bank** shows your tracked guild bank balance. See [[Guild Banks]].
- **Account Total** is the Warband Bank plus the current gold of every tracked character.
- The character list shows each character's current gold, target, and the difference from target. A `(*)` marks a character on another realm, and `[P]` marks a paused character.

## Token affordability

The Token card shows how many WoW Tokens your spare gold can buy right now, for example **Buys 9**, and roughly how long until you can afford the next one, for example **Next: ~6 days**. The estimate uses your recent earning pace.

Only Warband Bank gold counts. Gold sitting on your characters is their working capital, so it is left out on purpose. Hover the card for the in-game explanation.

## Weekly income

This Week uses the game's own weekly reset countdown, so it is correct on every region and realm with no hardcoded schedule. If it ever looks wrong, run `/wba weekly` or `/wba debuginfo` and include the output in a [[Reporting Bugs]] report.
