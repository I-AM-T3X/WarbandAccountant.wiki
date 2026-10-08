# Token Graph and History

## Token Graph

![Token Graph](images/06-TokenGraph.png)

A price graph for the WoW Token. The Range dropdown offers 24 Hours, 3 Days and 7 Days, and opens on 7 Days. Hover for a crosshair readout. The header shows the current price, High, Low and the number of points.

## Token History

![Token History](images/07-TokenHistory.png)

A full log of recorded prices with the change from the previous entry, newest first. It keeps up to 1,008 entries. `/wba token` opens this tab.

## How often prices are recorded

The addon asks for a new price on the schedule set in [[Settings]] under Update Frequency (5, 10, 20, 40 or 60 minutes). Points are never recorded closer than 4 minutes apart.

## Floating frame

A small draggable frame can show the current price anywhere on screen. Right-click it to open the history.

Options in [[Settings]] under Token Price:

- **Floating Frame** turns it on or off. It is on by default.
- **Show token icon instead of label** swaps the "WoW Token:" text for the icon.
- **Show price change arrow** adds an up or down arrow after a change.
- **Show weekly income on floating frame** adds a Weekly Profit line. This is off by default.

## Price alerts

Enable price alerts and set a Low and a High threshold in gold. You get a chat message when the price crosses either one. Alerts have a 4 minute cooldown so they do not spam.

## Importing old data

If you used the standalone Token Price Display addon, enable it once at the character select screen, log in, then press Import Legacy Token Data in [[Settings]]. Old history is merged in.

## Clearing

Clear Token History in the Danger Zone removes all stored price points. It cannot be undone.
