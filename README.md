# Spellcard Forge

A card editor for Magic-style spell cards that use dice for damage. Each card has three damage plaques
along the bottom: Tier I, Tier II and Tier III (a skill moves up one tier per upgrade). Each card also
belongs to a deck (a class, race, villain, lackey or item deck), which the game simulation in
`D:\Godot\villain-vs-heroes` reads.

A second mode, **Tiles**, edits the 24 board tiles (see [Tiles](#tiles)).

The local `index.html` has the tier plaques, the deck field and the Tile Creator. The online version below still shows
upcasts and has no tiles until it is republished from this file.

Online version: https://claude.ai/artifact/2RJSfrAuLrVAHKAF116Sm7

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole app: markup, styles and script in one file. |
| `manifest.webmanifest`, `icons/` | Let Android (Chrome) install the app on the home screen. |
| `sw.js` | Saves the app's files on the device so it opens without internet. |
| `docs/GDD.md` | Game Design Document for the board game these cards are for, and its Godot simulation. |
| `decks/spellcard-deck.json` | The arena deck: the 25 skills of the arena game (2026-12-05). |
| `decks/starter-deck.js` | The same deck, built into the app: the first time this version opens in a browser, it replaces every card saved there (once; later edits are kept). Like all of `decks/` it is git-ignored, so it stays off the public site, which starts empty. |

## Running it locally

Double-click `index.html` to open it in a browser. You don't need to install or build anything.

When you open it this way:

- The deck is saved in that browser (IndexedDB), separate from the online version.
  Clearing site data erases it, so use **Export** to keep a copy.
- Art is stored inside each card, shrunk to 1000 px.
- **Export PNG** and **Export** download files through the browser.
- Fonts (Google Fonts) and the PNG exporter (html2canvas from cdnjs) load from the internet.
  Opened from a file, the page still works offline with fallback fonts, but PNG export is unavailable.

## Handy to know

- **Undo:** deleting a card or resetting a tile shows an **Undo** button for 8 seconds.
- **Ctrl+S** adds the card you are editing to the deck, or saves an edit at once.
- **Arrow keys** move between options in the element, card type and harvest pickers, and switch Cards/Tiles.
- **On a phone** New card, Duplicate, Delete, Export PNG and Reset to default sit under **More** in the header,
  with a shortcut to the deck or tile list.
- Closing the page with a new card that was never added to the deck asks first.

## On an Android phone

The phone needs the folder served over HTTPS once (GitHub Pages, Netlify or similar; opening the file directly
doesn't work well on Android). Then:

1. Open the address in Chrome on the phone and choose **Add to Home screen** (or **Install app**) from the menu.
2. Open Spellcard Forge from the home screen. After the first visit it works offline: fonts and the PNG exporter
   are saved too.
3. Cards are saved on the phone only. Use **Export** now and then to keep a backup file.

Updates: when the hosted files change, the phone picks them up the next time it opens the app online.

## Merging decks

The online version is where decks meet. **Merge** (in the deck panel) adds a deck file to the deck you have open:

- Cards that aren't in the deck yet are added.
- When a card is in both, the one edited more recently wins, so merging the same file twice changes nothing.
- Deleting a card doesn't carry over. Delete it on each device, or it comes back on the next merge.

To combine the phone deck and the online deck:

1. On the phone: **Export**, which saves `spellcard-deck-<date>.json` to Downloads.
2. Open the online version (on the phone or the computer) and **Merge** that file.
3. In the online version: **Export**, then **Merge** that file on the phone so it gets the cards made elsewhere.

Cards copied from the online deck keep the id of their full-size online art, so merging them back reuses that
image instead of storing a smaller copy.

To bring the deck saved in `decks/` in, click **Merge** and choose `decks/spellcard-deck.json`.

## Backup file

**Exports are milestones; the backup file is the live copy.** Every Export is named with the day it was made
(`spellcard-deck-2026-12-06.json`, `deck-class-cleric-2026-12-06.json`); the browser adds (1), (2) for more on one day.

In Chrome or Edge on a computer, **Backup file…** under the deck's title links a file the Forge keeps up to date, for
example `decks/spellcard-deck.json` next to `index.html`. When you link it, any cards the file already holds are merged
in (the newer edit wins). After that, every change to a card or a tile is written to it a moment later, in the same
format as **Export all** (cards, tiles and art), so **Merge** brings it back into any browser. The line next to the
button says when it was last saved. The link is kept in this browser; after the browser restarts, click **Reconnect
backup** once to allow writing again. **Unlink** stops the updates and leaves the file as it is. Other browsers
(Firefox, Safari, phones) don't show the button: use **Export** there.

## Working with one deck

The deck picker under the search box lists every deck: the 8 classes, the 6 races, the villain, lackey and item
decks, and **No deck**, with the number of cards in each. Empty decks are listed too. Picking a deck:

- shows only that deck's cards;
- makes **New card** start in that deck;
- turns **Export all** into **Export deck**, which saves only that deck's cards (no tiles) as `deck-class-wizard-<date>.json`,
  `deck-race-elf-<date>.json` and so on. The file names its deck: `"deck": "class:wizard"`.

**All decks** shows every card again, and **Export all** saves every card plus the 24 tiles in `spellcard-deck.json`.
The picked deck is remembered in this browser. To move a card to another deck, change **Belongs to** in the editor.

**Merge** works the same for a one-deck file: its cards are added or updated, and nothing else changes.
For the game simulation, `python tools/sync_cards.py deck-class-wizard-<date>.json` (in `D:\Godot\villain-vs-heroes`)
replaces only the Wizard cards there and keeps the other decks.

## Colors

| Letter | Color | Theme |
|---|---|---|
| `N` | Nature | blue and green |
| `A` | Arcana | purple |
| `R` | Radiant | yellow and white |
| `V` | Violence | red |
| `C` | Calmness | colorless (silver) |
| `D` | Demonic | a chaotic mix of the other five |

### Card layout and mana

The frame takes its color from the elements in the cost: one element tints it (dark red for Violence,
deep teal for Nature, and so on), several elements blend their tints, and Demonic blends all five. A card with no
element in its cost keeps the navy frame. The gold borders stay gold on every card. The art sits in an oval ringed by six element medallions, always in the same seats:

| Seat | Element |
|---|---|
| top | Radiant |
| upper right | Calmness |
| lower right | Nature |
| bottom | Demonic |
| lower left | Violence |
| upper left | Arcana |

The six seats show the card's cost as orbs: an item's or regalia's crafting cost. Costs
are written like `AAAAA`: each element letter is one orb.
An element's first orb sits in its own seat; more orbs alternate clockwise, then counter-clockwise, outward from
there. An element never takes the seat facing it, which belongs to its opposite, so it can have at most 5 orbs.
Opposites are the facing seats: Radiant–Demonic, Calmness–Violence, Arcana–Nature.
The card's main element (`color`) seats first; other elements then fill the free seats in their own order.
The seat facing the main element shows the opposite element as an outlined, empty orb (5 Arcana orbs plus a
Nature outline, for example). Any other unused seat shows its own element's dimmed medallion. Generic resources
(numbers in the cost) are one bronze orb showing their total (`2DD` is two Demonic orbs and a bronze 2), in the
first free seat clockwise from the top. Orbs that don't fit trigger a warning in the editor.
Common cards can have no main element (`"color": ""`, **None** in the editor): no medallion glows, the frame stays navy
when the cost is empty, dice are bronze, and the empty art oval shows the card-type icon.

The top-right corner holds the expansion logo (an uploaded image) and nothing else. New cards start with the
logo of the card you were editing. The artist credit, if filled in, shows at the bottom right.

Below the art is the parchment: the name and a card-type icon (Lackey, Spell, Buff, Debuff or Item) at the top, with
a skill's band or an item's slot beside the icon, then rules text, a divider, and the flavor panel, which has a fixed
height. The three plaques along the bottom show only the damage dice for Tier I, II and III.
In rules text, `{2d6}` shows an inline die, `{R}` a color symbol and `*word*` italics.

### Skills and items

A card in a class deck is a **skill**. Each class has 7: 3 basic, 2 semi-ultimate and 2 ultimate, and the Skill
section shows how many of each the deck has. A skill starts at tier I and goes up one tier per upgrade, to tier III.
Every upgrade costs the same for every skill (1 of the hero's class element, or 2 of their race's element; GDD 7.5),
so skills have no cost of their own and the editor hides the cost field for them. (Action points are hidden for now:
no AP field and no AP on the card. Picking a band still stores its usual `ap` in the file.)

Skills and villain cards also have two **lair arena** grids, each 3×3 (GDD 17.1): **Used from**, the squares the user
must stand on to use it, and **Affects**, the squares it hits. Each grid is on the **Heroes** or the **Villain** side of
the arena, picked with the switch above it: an attack goes from the heroes' side to the villain's, a heal from the
heroes' side to the heroes'. A grid is **blue on the heroes' side and red on the villain's**; the card prints no side
name. A side has three lines (back, middle, front), drawn as columns. Used from runs back to front left to right.
Affects on the other side runs front to back, so on the card the two fronts face each other across the rules; Affects
on the user's own side (a heal, a buff) runs back to front like Used from, because it is the same grid. Tap squares in the *Lair arena* section to switch them on. A new card is used from every square of its owner's side (the
villain's, for villain cards) and affects nothing on the other side until you pick squares.

**Skills and villain cards are horizontal and have no art.** From left to right: the Used from grid, then the
name, band and rules text with the three tier plaques under them, then the Affects grid, each coloured by its side. The editor hides the
art, flavor text, logo and credit for these cards. Villain cards can still have a cost in the editor, but the
horizontal card doesn't draw it.

A card in a Weapon, Armor or Consumable deck is an **item** that fills a hero's slot of that kind; a card in a
regalia deck is one of the villain's craftable items. Both have a **crafting cost**, where a number is generic
resources of any element.

## Deck file format

```json
{
  "app": "spellcard-forge",
  "version": 2,
  "cards": [
    {
      "id": "example-tide",
      "v": 2,
      "name": "Tidecaller's Lash",
      "color": "N",
      "cost": "1NN",
      "type": "Spell — Evocation",
      "rarity": "rare",
      "rules": "… It takes {3d4} cold damage …",
      "flavor": "",
      "deck": "class:druid",
      "hasDamage": true,
      "dmg": { "count": 3, "die": 4, "bonus": 0, "type": "cold" },
      "tier2": { "count": 4, "die": 4, "bonus": 1 },
      "tier3": { "count": 5, "die": 4, "bonus": 2 },
      "artData": "data:image/jpeg;base64,…",
      "artX": 50, "artY": 50,
      "artist": "", "number": "002"
    }
  ]
}
```

- `dmg` is the Tier I damage (and holds the damage type), `tier2` and `tier3` the Tier II and III damage.
  `hasDamage: false` hides the three plaques, for armor, buffs and other cards without damage; the text box then takes the extra space.
  If a card leaves it out, `hasDamage` counts as true.
- Cards saved with an upcast (`upCost`, `up`, `hasUpcast`) are converted when loaded or merged: Tier II is the
  damage plus one upcast and Tier III the damage plus two. A card without an upcast gets the same damage on all three tiers.
- `deck` is the deck the card belongs to: `class:warlock`, `race:elf`, `villain:lich`, `regalia:lich`, `lackey:lich`,
  `item:weapon`, `item:armor`, `item:consumable` and so on, or empty for no deck. See [Working with one deck](#working-with-one-deck).
  The classes are Warlock, Barbarian, Cleric, Shaman, Artificer and Monk. Cards still in a cut class deck (Wizard,
  Druid, Paladin) keep it and are listed under "Other".
- `band` (`basic`, `semi` or `ultimate`) and `ap` (1–3) are used by skills, the cards in class decks. Cards without
  them load as basic 1 AP skills. The editor hides AP for now. On a skill, `dmg`, `tier2` and `tier3` are the skill's own tiers I, II and III.
- `usedFrom` and `affects` are lair-arena squares (skills and villain cards): lists of square numbers 0–8 by line,
  `0–2` the back line, `3–5` the middle and `6–8` the front, each line's lanes in order (lane 1 drawn on top). So
  `[6, 7, 8]` is the whole front line. Cards without them load as usable from every square and affecting none.
- `usedFromSide` and `affectsSide` say whose side of the arena each grid is on: `heroes` or `villain`. Cards without
  them load as used from their owner's side (`villain` for villain decks, else `heroes`) and affecting the other.
- `cost` is an item's or regalia's crafting cost. A number is generic resources. Skills don't use it (an older skill
  card may still carry one; it is ignored).
  (`up1`, `up2` and `up3`, per-tier level-up costs from a short-lived version, are dropped when a card loads.)
- `kind` is the card type shown as an icon: `lackey`, `spell`, `buff`, `debuff` or `item`. Cards without it get a type guessed from their old `type` text.
  `type` and `rarity` are still kept in the file but no longer shown on the card.
- `rarity` is one of `common`, `uncommon`, `rare` or `mythic`.
- `die` is one of 4, 6, 8, 10, 12 or 20.
- `dmg.type` is empty or one of the game's damage types: physical, fire, lightning, arcane, radiant, necrotic, or healing for a heal. Older D&D types load as the nearest one (bludgeoning, piercing and slashing become physical); the rest load as no type.
- `logoData` holds the expansion logo as an embedded PNG. `number` is kept in the file but no longer shown on the card.
- `artData` holds the card art as an embedded image. `artX` and `artY` set which part of the image shows (0–100).
  A card can have both `artData` and `artId`: the image itself, plus the id of the same image in the online version.
- `updatedAt` is when the card was last edited (milliseconds since 1970). Merge keeps whichever copy has the larger value.
- Cards without `"v": 2` use the old color letters (W U B R G P). Merge converts them automatically.

## Tiles

The **Cards / Tiles** switch at the top opens the Tile Creator, for the arena's tiles (GDD 3.2). Each side has a pool
of 27 tiles and draws 9 of them for its 3×3 grid; a tile's HP is rolled when it is drawn.

| Heroes' pool | Villain's pool | Count | HP | Picked after a defeat |
|---|---|---|---|---|
| Resource | Resource | 3 per element = 18 | 2d8 | 1 of its element |
| Wildcard | Wildcard | 4 | 2d8 | 1 of any element |
| Village (Weapons, Armor, Training, Consumables) | Lackey lair | 4 | 3d8 | Heroes: an item (later). Villain: a random lackey |
| City | Villain lair | 1 | 4d8 | Heroes: any item (later). Villain: the lackey of its choice |

A tile's frame is **blue on the heroes' side and red on the villain's**, with a shield or a skull in the corner, like
the skill cards' grids. The left medallion shows what the tile gives, the plaque on the right its HP dice. The tile names
are placeholders to rename.

**Heroes / Villain** above the tile list picks the side; **One tile / Whole pool** above the preview shows the tile being
edited, or all 27 tiles of that side at once (pick one to edit it). Every tile has a name, art, focus sliders, rules text
and flavor text; with no rules text it shows what it gives. The set is fixed: tiles are edited, not added or deleted. A
tile that was never edited is marked *default* in the list, and **Reset to default** brings it back. Edits save as you
type, in the same place as the deck. **Export PNG** saves the tile as an image.

**Export all** writes the cards and all 54 tiles into one file (`"tiles": [...]` next to `"cards"`), and **Merge** brings
tiles in too: a tile in the file replaces the one here when its edit is newer. `python tools/sync_cards.py` in
`D:\Godotillain-vs-heroes` copies the tiles' names and text to `data/arena/tiles.json`; the simulation takes the pools
from `data/arena/rules.json`.

Tile record: `id` (fixed, e.g. `h-res-r1`, `h-wild-2`, `h-village-armor`, `h-city`, `v-res-d3`, `v-lackeylair-1`,
`v-villainlair`), `side` (`heroes`, `villain`), `kind` (`resource`, `wildcard`, `village`, `city`, `lackeyLair`,
`villainLair`), `element` (resource tiles), `service` (villages), `name`, `rules`, `flavor`, `artData` / `artId`,
`artX`, `artY`, `updatedAt`. Tiles from the old 24-tile board are ignored.

## Changing the app

Everything is in `index.html`:

- `COLORS` near the top of the script holds each color's frame, bar, symbol and dice colors.
  The Demonic frame is built from the other five right after it.
- `symbolSVG` draws the color symbols, and `DIE_SHAPES` draws the dice.
- `renderCard` builds the card markup. The card's CSS is under `the card` in the stylesheet,
  with sizes in `cqw` (100cqw is the card's width).

These local edits don't change the online version, which is published separately on claude.ai.
After changing a hosted copy, bump `CACHE` in `sw.js` if you also changed the icons or manifest.
`index.html` itself always loads fresh when the phone is online.
