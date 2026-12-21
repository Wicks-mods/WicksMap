# Changelog

## 0.1.3 (2026-12-21)

### Fixed

- "Interface action failed because of an AddOn", naming Wick's Map, when
  the world map was clicked in combat. The right-click menu was hooked
  into the game's own click handling, which made every click on the map
  count as the addon's, and the game refuses a map change from an addon
  in a fight. The right-click is caught by a frame of the addon's own
  now, and nothing of it sits in the game's click handling.
- In combat the mouse wheel no longer changes map level, on either
  client, for the same reason. It zooms within the map as the game does,
  and changes maps again when the fight ends.

## 0.1.2 (2026-11-21)

### Fixed

- CurseForge now installs WickCore along with this addon. No file said it
  was needed, so the app installed the addon alone and it could not run.
- The message shown when WickCore is missing says where to get it.

## 0.1.1 (2026-11-15)

- Shows in the game's addon list with an icon and the two-tone Wick title, under a Wick's Mods heading.

## 0.1.0 (2026-10-23)

The first release.

### Added

- Scrolling the world map moves between levels: in over a continent opens
  it, in over a zone opens that, out goes back up. Where a map zooms, the
  game's own zoom runs to its end first.
- Each zoom step glides instead of jumping, with one spot held still, and
  a new level opens zoomed so that spot stays there. Can be turned off.
- With the cursor over the part of the map you are in, the zoom closes in
  on you and brings you toward the middle; anywhere else, or with Shift
  held, it zooms where the cursor is. Can be turned off.
- A short zoom between levels, drawn from the game's own map art, with the
  smaller map coming in from its place on the larger one. Can be turned
  off.
- Zoomed in on a zone, the minimap's terrain tiles fade in under the map's
  pins, on the Eastern Kingdoms, Kalimdor and Outland. At the game's
  closest zoom it is all terrain, and the wheel goes on past that step,
  about as close as the minimap's closest zoom; scrolling on once there
  leaves the view where it is. Can be turned off.
- Pins of your own: right-click the world map to add one with a name, a
  note and a raid marker icon. Kept between sessions on every character,
  shown on their zone and smaller on the continent. Hover to read one,
  left-click to head there, right-click to change or delete it.
  Shift+right-click still goes up a level.
- Left-click a pin to head for it: it glows, and a small window with an
  arrow and the distance in yards points the way, clearing on arrival.
  Left-click again to stop; deleting the pin stops it too.
- The same menu sets a waypoint anywhere, with the same arrow. On Forever
  it is the game's own waypoint, also shown on the world map and the
  minimap; on TBC a marker of ours on the map. One place to head for at a
  time.
- From chat you can pin the spot you are standing on, list your pins, or
  set a waypoint by its coordinates. The README lists the commands.
