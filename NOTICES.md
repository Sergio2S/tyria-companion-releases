# Tyria Companion: notices and credits

Tyria Companion is an unofficial fan project for Guild Wars 2. It is not affiliated with, endorsed,
sponsored or approved by ArenaNet or NCSOFT.

Tyria Companion's own work is under the terms in [LICENSE](LICENSE). The material below belongs to other
people, is used with credit, and is **not** covered by that license: it stays under its owners' own terms.

## Guild Wars 2 (ArenaNet and NCSOFT)

Game data, names and text, item, skill and achievement icons, map tiles and other game art come from
Guild Wars 2 and its official API (api.guildwars2.com, render.guildwars2.com and the official map tiles).
They are used under ArenaNet's Content Terms of Use for non-commercial fan projects
(https://www.guildwars2.com/en/legal/guild-wars-2-content-terms-of-use/), which the API's own terms of
use point to. All rights to that content remain with ArenaNet and NCSOFT.

©2010–2026 ArenaNet, LLC. All rights reserved. Guild Wars, Guild Wars 2, Guild Wars 2: Heart of Thorns,
Guild Wars 2: Path of Fire, Guild Wars 2: End of Dragons, Guild Wars 2: Secrets of the Obscure,
Guild Wars 2: Janthir Wilds, Guild Wars 2: Visions of Eternity, ArenaNet, NCSOFT, the Interlocking NC
Logo, and all associated logos and designs are trademarks or registered trademarks of NCSOFT Corporation.
All other trademarks are the property of their respective owners.

## Guild Wars 2 Wiki

Parts of the app are built from the Guild Wars 2 Wiki (https://wiki.guildwars2.com): NPC, event and hero
challenge locations, portals and asura gates and what they need, the names and pages of map points (hero challenges, mastery insights, vistas), raid, strike, fractal and story walkthrough notes, how-tos and achievement hints of the legendaries, the event timer schedule,
Hall of Monuments lists, salvage rates and some map icons. Text written by the wiki's contributors is
available under the GNU Free Documentation License 1.3 (https://www.gnu.org/licenses/fdl-1.3.html), and
the parts of Tyria Companion taken from it stay under that license, credited to the wiki's contributors
(each page's history on the wiki lists them). Game content shown on the wiki belongs to ArenaNet and
NCSOFT and is not under the GFDL (https://wiki.guildwars2.com/wiki/Guild_Wars_2_Wiki:Copyrights).

The map pictures of Eternity's Garden, Leyspring Hollows and Nexus of Eternity are read from the wiki when the
app runs. They were made by that_shaman (https://thatshaman.com) from ArenaNet's in-game map art, which stays
under ArenaNet's terms above.

## Build guides

The guide library holds build names, template codes, trait, skill and gear choices and links to the
original guides from Snow Crows (https://snowcrows.com, including its hero point tours),
MetaBattle (https://metabattle.com) and GuildJen (https://guildjen.com). The guides and their text belong
to their authors; the app links to each original page. The benchmark numbers the ArcDPS card compares with are
from Snow Crows (https://snowcrows.com/benchmarks).

## Data from other projects

- **crafty_legend** by PieOrCake (https://github.com/PieOrCake/crafty_legend), MIT License as stated in
  its README: Mystic Forge and crafting recipes and item ids (`src/data/recipes.json`,
  `src/data/items.json`). The MIT permission notice is reproduced below.
- **gw2helper** by dominikcz (https://github.com/dominikcz/gw2helper), MIT License,
  Copyright (c) 2022 dominikcz: the Perfected Envoy armor tree. The MIT permission notice is reproduced
  below.
- **LegendaryTracker_GW2** by Solruu (https://github.com/Solruu/LegendaryTracker_GW2, GPL-3.0): its
  captures of Guild Wars 2 Wiki tables were a reference for the legendary step lists. No code from that
  project is included.
- **Tekkit's All-In-One marker pack**, Copyright (c) 2012-2026 Tekkit's Workshop
  (https://www.tekkitsworkshop.net): the heights of waypoints, vistas and hero challenges, matched to the
  official map data by `src/gen_heights110.py`, and the positions of 18 portals no other source has
  (`src/gen_portals144.py`). Only those numbers are used; no markers, trails,
  icons or text from the pack are included. The farming routes that name Tekkit's
  Workshop are read from the player's own copy of the pack; `src/p140/farm.json` only holds which files to look for.
- **gw2timer.com** (https://gw2timer.com, https://github.com/Drant/gw2timer): the positions of the portals and asura gates of
  Central Tyria and Heart of Thorns (`src/p144/portals.json`, made by `src/gen_portals144.py`). Only the coordinates are used.
- **Lady Elyssa's Guides** (https://github.com/LadyElyssa/LadyElyssaTacoTrails): the built-in farming routes and
  their spots (`src/p140/farm.json`, made by `src/gen_farm140.py`). The pack's README allows using its trails and
  markers in Guild Wars 2 projects with attribution. The difluorite crystal spots beside them are from the wiki.
- **Elite Insights** (https://github.com/baaron4/GW2-Elite-Insights-Parser), MIT License,
  Copyright (c) 2018 baaron4: skill ids and names of boss mechanics (`src/p133/arc.json`), species
  ids of bosses and training golems (`src/p137/boss.json`). The MIT
  permission notice is reproduced below.
- **arcdps-food-reminder** by Zerthox (https://github.com/Zerthox/arcdps-food-reminder), MIT License,
  Copyright (c) 2021 Zerthox: the effect ids of food and utility items (`src/p133/arc.json`). The MIT
  permission notice is reproduced below.

MIT License text, as it applies to crafty_legend, gw2helper, Elite Insights and arcdps-food-reminder:

> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
> associated documentation files (the "Software"), to deal in the Software without restriction, including
> without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the
> following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial
> portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT
> LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO
> EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
> IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR
> THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Programs the app can download when you ask it to

These are not part of Tyria Companion. When you press Install, the app downloads them from their makers to
your PC; they stay under their makers' terms.

- **Tekkit's All-In-One marker pack** by Tekkit's Workshop (https://www.tekkitsworkshop.net), for its farming routes,
  downloaded from that site with "Get Tekkit's routes", or read from the copy Blish HUD already has. It stays in a
  folder on your PC; no route, marker, icon or text of it is in this app, its releases or its saved data.
- **ArcDPS** by deltaconnected (https://www.deltaconnected.com/arcdps/), from that site. Its log format's notes
  (https://www.deltaconnected.com/arcdps/evtc/) list which bosses its "target" number counts; the card uses those numbers.
- **arcdps-bhud**, the Blish HUD ArcDPS bridge (https://github.com/blish-hud/arcdps-bhud), Apache License 2.0.
- **Healing Stats** by Krappa322 (https://github.com/Krappa322/arcdps_healing_stats), MIT License. Optional.

## Fonts

Alegreya and Alegreya Sans by Juan Pablo del Peral (HT Fonts), SIL Open Font License 1.1. The app loads
them from Google Fonts when it runs; they are not part of the app file.
