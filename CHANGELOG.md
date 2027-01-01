# Changelog

## 1.3.0 - 2027-01-01

### Features
- **`animations: false`**: stops everything that moves in one card, its animations and its transitions, and keeps its states and its buttons. In YAML and in the visual editor, for the full card and the mini card. Nothing changes without it, and the reduced motion setting of the system still stops them everywhere.

### Performance
- The JavaScript files of the release are minified: they are about a quarter smaller, so dashboards download and read them faster. Nothing else changes.

## 1.2.10 - 2026-12-27

### Fixes
- With the classic header (`illustration: false`), a page scrolled to its end no longer moves up when the card is drawn again.
- When a value changes, the card is updated in place instead of being written again: hover, focus, scroll and animations are kept.

## 1.2.9 - 2026-12-26

### Fixes
- The dashboard no longer jumps back up when the card is drawn again.
- The keyboard focus stays on its button when the card is drawn again.

## 1.2.8 - 2026-12-10

### Fixes
- Translations: a card built before its language had loaded — masonry view, a view kept in cache, a cold start of the mobile app — is now redrawn in that language once it is in, attached to the page or not; a language file that fails to load is fetched again (after 1, 2, 4, 8 then 16 s); the language picked in Home Assistant is fetched at start-up as well as the page's. The visual editor's labels and options follow too.
- Buttons follow the ha-* charter: outlined on a see-through face, no fill — the popup's Cancel and confirm buttons, the round ring button, the *Ring* button of the tiles and the popup's presets; the confirm button and the active one with an accent outline and icon.

## 1.2.7 - 2026-12-10

### Fixes
- Status pill: placed again whenever the card's width changes, even by a fraction of a pixel. The width was rounded, so a card crossing a CSS breakpoint by a quarter of a pixel kept the old placement, the title cut beside the label.

## 1.2.6 - 2026-11-27

### Fixes
- Idle states use the theme's secondary text colour (`--secondary-text-color`), like every ha-* card.
- Items away, with a low battery or not seen: the tile background stays neutral, the tinted icon, border and state show it (card charter).

## 1.2.5 - 2026-11-24

### Maintenance
- The card source is split into ES modules: `src/` (entry `src/index.js`), cut at its sections, with the translations in one file per language (`i18n/<lang>.js`). `scripts/bundle.mjs` concatenates them back, in their original order, into the same single file and per-language files as before; the tests evaluate that bundle.

## 1.2.4 - 2026-11-22

### Performance
- Card picker: the previews are back (`preview: true`), and light. Each card's preview is drawn only once it scrolls into view of Home Assistant's card picker, which otherwise builds the preview of every card at once: until then it holds Home Assistant's state (no render, no history request, no animation). On a dashboard or in the card editor the card is drawn as before.

## 1.2.3 - 2026-11-22

### Performance
- Card picker: the cards no longer ask Home Assistant for a live preview (`preview: false` in `window.customCards`). The picker drew every card at once (history requests, animations), which made the list slow to open; it now shows each card's description instead.

## 1.2.2 - 2026-11-20

### Fixes
- Automatic list: phones are left out as the README says — iCloud devices (iPhone, iPad, Mac), and the phones, tablets and computers that Google Find My Device and SmartThings Find also list (by their device's model or name). List them in `trackers` to show them anyway.
- Last seen: a timestamp sensor named *last seen* (*last located*, *last update*) is picked before a looser name with *seen* in it.
- Visual editor: `trackers` written as objects (`entity`, `name`, `icon`…) is YAML-only — the field is hidden instead of showing blank entity pickers that would rewrite the list as plain entity ids.
- README: `show_items`, `show_seen` and `collapsed` are marked *both* (the mini card's expanded view uses them, and its editor shows them).

### Performance
- The number of states is counted once per update for every card on the page (it was counted twice per card), the time and distance formats are made once per language, and the cache of the visual editor's successive configurations stays small.

## 1.2.1 - 2026-11-18

### Fixes
- Illustrated header: `auto` now follows the Home Assistant theme alone — a light theme keeps the day picture after sunset, a dark theme still shows the night one.

## 1.2.0 - 2026-11-17

### Features
- Illustrated header, 90 px on the full and the mini card: a street map with home in the middle of a radar whose beam sweeps and a pin per item in its own colour (round home, or at its direction and distance when away, with a dashed route to the farthest one), over a 10 px map strip.
- The header follows the state: all home in green, items away in blue (their pins bob), a low battery in amber (a battery blinks by the pin, the item and its level in the subtitle), an item not seen in red (its pin fades and pulses); the round icon takes the same colour.
- Day and night pictures: night when `sun.sun` is below the horizon or with the dark theme; `illustration_theme: day | night` forces one. `illustration: false` keeps the classic header with its status chip. Both options are in the visual editors.
- The status pill is back in the illustrated header, in the icon's colour (Home, N away, Low battery, Not seen); the subtitle no longer repeats it. In both headers it is placed by measurement, in every language: on the title row right after the title only when the whole title and its whole label fit there, otherwise on its own line under the subtitle (cut to one line); only its dot when the banner has no room left above its ground strip, and on a card of 200 px or less. The mini card's detail button sits in the banner's top-right corner, in the frosted style of the other cards, the map stepping aside for it.
- The classic header (`illustration: false`) has the same status pill, placed by the same rule; its subtitle no longer counts the items away.
- Night picture with the dark theme even while the sun is up (as the other cards).

## 1.1.0 - 2026-11-16

### Features
- New look, common to the other cards: the radar as the card's illustration next to how many items are home, with lines for those away (and the farthest), the items not seen or with a low battery and when they were all last seen.
- Items as tiles: grey at home, tinted blue when away, amber with a low battery, red when not seen; pills for the last seen time and the battery, and a *Ring* pill whose bell shakes while it rings.
- Mini card: the small radar, the same lines and a round button to ring an item: the first one not seen, else away, else at home (its name in the button's tooltip).

### Fixes
- Ring button: the button that plays a sound is chosen first, a locate button only when there is none, and never one that stops the sound (Google Find My Device has play sound, stop sound and locate).
- Tractive: the collar's buzzer switch rings it (`switch.turn_on`) when there is no button.
- Not seen: an item marked as lost by its integration (an `is_lost` attribute or a *lost* binary sensor) counts as not seen, whenever it was last seen.
- Private BLE Device and iBeacon: the estimated distance is shown next to the place.
- Bermuda: the tracker's `area` attribute gives the room when there is no area sensor.
- Ring button: matched on the button's own name, so a device called *Keyring* no longer rings with its *Restart* button; a lost connection or signal no longer counts as lost.
- Tractive: a click on a buzzer already on turns it off.
- Dark theme: the *Ring* pill and the bell read better; the radar's dots no longer cover each other and stay inside the disc.

## 1.0.0 - 2026-11-16

First release.

### Features
- **Tracker Card** (`custom:tracker-card`): a radar around home with each tracked item at its direction and distance, and the items with their place (home and room, zone, away), last seen time, distance, battery and a ring button.
- **Tracker Mini Card** (`custom:tracker-mini-card`): a small radar and where the first items are, the items not seen first; the detail button switches to the full card.
- Tile, Bermuda, Private BLE Device, iBeacon, Google Find My Device, SmartThings Find, Apple Find My, iCloud, Tractive, Fressnapf, PAJ GPS and Traccar trackers found on their own, with the battery, Bermuda area, last-seen sensor and ring button of their devices.
- Items not seen for a day in red, low batteries in orange, with a chip in the header.
- Animations of the radar's sweep and of an item ringing.
- Visual editor for both cards; light and dark themes; kilometres or miles; 22 languages, English in the bundle and every other language in its own file loaded on demand.
