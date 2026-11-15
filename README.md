<p align="center"><img src="images/wick-thumb-map-2x.png" alt="Wick's Map" width="460"></p>

# Wick's Map

<!-- wick:badges:start -->
[![Downloads](https://img.shields.io/curseforge/dt/1761623?style=flat-square&labelColor=171124&label=downloads&color=4FC778)](https://www.curseforge.com/wow/addons/wicks-map)
![TBC Anniversary](https://img.shields.io/badge/client-TBC%20Anniversary-383058?style=flat-square&labelColor=171124)
![Forever](https://img.shields.io/badge/client-Forever-383058?style=flat-square&labelColor=171124)
[![License](https://img.shields.io/badge/license-MIT%20%2B%20trademark-383058?style=flat-square&labelColor=171124)](LICENSE)
[![Discord](https://img.shields.io/badge/discord-join-4FC778?style=flat-square&labelColor=171124)](https://discord.gg/GWGTMhYBZY)
<!-- wick:badges:end -->

> Scroll the world map from the world to a continent to a zone, and right-click to drop a waypoint. TBC Classic Anniversary and Forever.

Part of the **[Wick suite](https://github.com/Wicks-mods/WickSuite)**: precision addons built around a single fel-green-on-deep-purple aesthetic. Built on [WickCore](https://github.com/Wicks-mods/WickCore).

## What it does

- **Scroll to move between levels.** Scroll in over a continent on the
  world map and it opens; scroll in over a zone and that opens. Scroll out
  to go back up. Where a map can zoom, it zooms all the way first.
- **A smooth zoom that stays put.** Each step glides instead of jumping,
  with one spot held still, and a new level opens zoomed so that spot
  stays put.
- **Zoom in on yourself.** With the cursor over the part of the map you
  are in, the zoom closes in on you and brings you toward the middle.
  Point anywhere else, or hold Shift, and it zooms where the cursor is.
- **A zoom, not a cut.** The map you leave grows away around the one you
  arrive at, which comes in from its real place on the larger map. It
  takes under half a second, and can be turned off.
- **Terrain when you zoom in close.** Over the second half of a zone's
  zoom the minimap's terrain fades in under the map's pins (you, your
  party and the quest markers stay on top), about two and
  a half times as fine as the painted map. At the game's closest zoom it
  is all terrain, and the wheel keeps going, about as close as the
  minimap's closest zoom. It shows the ground as it is, explored or not,
  and can be turned off.
- **Pins of your own.** Right-click the world map and add a pin: a name
  (it starts as the name of the place), an optional note, and one of the
  eight raid marker icons. Pins are kept between sessions, on every
  character, and show on their zone and, smaller, on the continent. Hover
  one to read it, left-click it to head there, right-click it to change
  or delete it. Shift+right-click still goes up a level.
- **Head for a pin.** Left-click one and it becomes where you are
  heading: it glows, and a small window with an arrow and the distance in
  yards points the way and clears it when you arrive. Left-click it again
  to stop; delete it and the heading goes with it.
- **Or a waypoint anywhere.** The same menu sets a waypoint where you
  clicked, with the same arrow. On Forever it is the game's own waypoint,
  so it also shows on the world map and the minimap; on TBC it is a marker
  of ours on the map. One place to head for at a time: a pin replaces a
  waypoint and a waypoint replaces a pin.

It uses the game's own world map, so quest, flight point and party
markers all stay where they are. During a fight on Forever the wheel does
what it always did.

## Install

Requires **[WickCore](https://github.com/Wicks-mods/WickCore)**. Extract both
folders into `World of Warcraft\_anniversary_\Interface\AddOns\` for TBC
Classic Anniversary, or into the `Interface\AddOns\` folder of your Forever
install.

## Usage

Everything is on the world map and in the options under Wick's Mods. From
chat:

| Command | Effect |
|---|---|
| `/wmap` | Open the options |
| `/wmap pin Herbs` | Pin the spot you are standing on (the name is optional) |
| `/wmap pins` | List your pins |
| `/wmap 45.2 61.8` | A waypoint at those coordinates in the zone you are in |
| `/wmap clear` | Take the waypoint away |

`/wickmap` is the same command.

## More from Wick

<!-- wick:suite-table:start -->
| Addon | GitHub | CurseForge |
|---|---|---|
| **Wick's TBC BIS Tracker** | [repo](https://github.com/Wicks-mods/WickidsTBCBISTracker) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-tbc-bis-tracker) |
| **Wick's CD Tracker** | [repo](https://github.com/Wicks-mods/WicksCDTracker) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-cd-tracker) |
| **Wick's Trade Hall** | [repo](https://github.com/Wicks-mods/WicksTradeHall) | [CurseForge](https://www.curseforge.com/wow/addons/trade-hall) |
| **Wick's Macro Builder** | [repo](https://github.com/Wicks-mods/WicksMacroBuilder) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-macro-builder) |
| **Wick's Combat Log** | [repo](https://github.com/Wicks-mods/WicksCombatLog) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-combat-log) |
| **Wick's Stats** | [repo](https://github.com/Wicks-mods/WicksStats) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-stats) |
| **Wick's Quest Key** | [repo](https://github.com/Wicks-mods/WicksQuestKey) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-quest-key) |
| **Wick's Totems and Things** | [repo](https://github.com/Wicks-mods/WicksTotemsAndThings) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-totems-and-things) |
| **Wick's Bags** | [repo](https://github.com/Wicks-mods/WicksBags) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-bags) |
| **Wick's Travel Form** | [repo](https://github.com/Wicks-mods/WicksTravelForm) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-travel-form) |
| **Wick's Ledger** | [repo](https://github.com/Wicks-mods/WicksLedger) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-ledger) |
| **Wick's Wardrobe** | [repo](https://github.com/Wicks-mods/WicksWardrobe) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-wardrobe) |
| **Wick's Survivors** | [repo](https://github.com/Wicks-mods/WicksSurvivors) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-survivors) |
| **WickCore** | [repo](https://github.com/Wicks-mods/WickCore) | [CurseForge](https://www.curseforge.com/wow/addons/wickcore) |
| **Wick's Comforts** | [repo](https://github.com/Wicks-mods/WicksComforts) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-comforts) |
| **Wick's Beasts and Things** | [repo](https://github.com/Wicks-mods/WicksBeastsAndThings) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-beasts-and-things) |
| **Wick's Stances and Things** | [repo](https://github.com/Wicks-mods/WicksStancesAndThings) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-stances-and-things) |
| **Wick's Seals and Things** | [repo](https://github.com/Wicks-mods/WicksSealsAndThings) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-seals-and-things) |
| **Wick's Conjures and Things** | [repo](https://github.com/Wicks-mods/WicksConjuresAndThings) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-conjures-and-things) |
| **Wick's Poisons and Things** | [repo](https://github.com/Wicks-mods/WicksPoisonsAndThings) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-poisons-and-things) |
| **Wick's Demons and Things** | [repo](https://github.com/Wicks-mods/WicksDemonsAndThings) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-demons-and-things) |
| **Wick's Gear** | [repo](https://github.com/Wicks-mods/WicksGear) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-gear) |
| **Wick's UI** | [repo](https://github.com/Wicks-mods/WicksUIForever) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-ui) |
| **Wick's Reminders** | [repo](https://github.com/Wicks-mods/WicksReminders) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-reminders) |
| **Wick's Map** | [repo](https://github.com/Wicks-mods/WicksMap) | [CurseForge](https://www.curseforge.com/wow/addons/wicks-map) |

**Community:** [Discord](https://discord.gg/GWGTMhYBZY)
<!-- wick:suite-table:end -->

## License

Code is MIT. The Wick name, logomark and visual system are trademarks; see
[LICENSE](LICENSE).
