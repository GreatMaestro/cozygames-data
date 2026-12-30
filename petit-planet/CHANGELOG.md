# Petit Planet data changelog

## Data v1 — 2026-12-07

First catalog, built by the data-builder from Petit Planet Wiki (Fandom), PetitHub, petitplanetwiki.net and petitplanetcalc.com.

- 17 neighbors: birthday, species, role, galaxy, furniture set, gifts, voice. Journey milestones for Isaki and Yunguo.
- 14 flower species, 93 colors, 48 breeding rules (18 confirmed by two sources).
- 138 fish, 96 bugs, 82 shore dwellers, 17 crops with their 5 variants.
- Disputes kept: Elsasani / Esassani (name), Tika's role.

## Data v2 — 2026-12-07

- English critter names from petitplanetwiki.net (e.g. "Burton's Mouthbrooder"); 41 names no longer end in "Icon" or "Render". Item ids are unchanged.
- 14 critters renamed to their wiki names (e.g. Calico Koi, Common Bluebottle, Pea Pebble Crab). Rainbow Porgy (Радужный пагр) still has no English source.
- Elsasani, Glenn, Mobai, Mors and Trixie marked as main-story characters, who have no gift preferences.
- 6 shore dwellers and bugs now matched to Fandom: kind, season and Omnidex number added.

## Data v3 — 2026-12-08

From the petitplanetwiki.net creature tables, used with the site team's permission:

- Season for 315 of 316 critters (was 40), in English and Russian: Year-Round, Winter, Spring, Summer, "Winter, Spring" and "Spring, Summer". For example, Kaluga and Tiger Puffer are "Winter, Spring". Rainbow Porgy still has no English source.
- Size range and the ★★★ sell price in Dough for 296 critters. The site has no price yet for some fish (e.g. Kaluga) or not for every star tier; those are left empty.
- petitplanetwiki.net images added as a fallback for every matched critter.
- Season is now a filter in the collection.

## Data v4 — 2026-12-09

Crop prices from gameta.gg, used with the site's permission:

- Sell price for every crop, for each quality from Stunted to Dreamcrown (e.g. Tomato: 12, 24, 50, 50, 300 Dough), and its 4 Radiant Crowns with their prices.
- Where seeds come from, the seed price (2 Dough at Glenn's Goods), seeds a day, the farming level that unlocks them, and up to 3 crops a harvest. Garlic, Dragon Fruit and Blueberry seeds come from Islet Exploration and Passion Fruit from neighbor events, so they have no seed price.
- Passion Fruit now has its harvest count (3).

## Data v6 — 2026-12-10

- Rarity for 315 critters from the petitplanetwiki.net tables: Common, Rare or Stellar (Обычная, Редкая, Звёздная). gameta.gg's grey, purple and gold tiles agree on every one.
- The 20 Winter Depths fish had their spot and region the other way round (PetitHub lists the two columns in reverse for that set): Kaluga is now "Plains lakes" in Hexia, Cherry Salmon "Under a waterfall" in any region.
- Hexia islet critters are in zone H83, as gameta.gg and the game have it (PetitHub wrote H38).
- Elsasani's name is no longer disputed: gameta.gg confirms Elsasani; only the Fandom wiki had Esassani.
- Redmoon Snakehead's Russian name is "Краснолунный змееголов" (was "Поимка краснолунного змееголова").
- Newer sizes from petitplanetwiki.net for Bubble-Tip Anemone, Blue Crab and Sea Pineapple.

## Data v7 — 2026-12-09

From gameta.gg's fish, bug and shore creature pages (English and Russian), used with the site's permission:

- Three new facts for all 316 critters: the Omni-Gallery hall and zone (e.g. Kaluga: "Aquarium · Large Freshwater Zone", «Аквариум · Большая пресноводная зона»), the Radiant variant ("Can be caught as a Radiant"; gameta has one for every critter) and, for 161 critters, the Omni-Gallery tasks (e.g. Hummingbird Hawkmoth: "Collect 10", "Collect 1 over 1.45 Li").
- "Rainbow Porgy" is Red Tilapia: gameta's Russian page for Red Tilapia is «Радужный пагр», on the same Hexia islet (zone H83) river. Its English name is now Red Tilapia; the id (`fish.rainbow-porgy`) is unchanged, so progress is kept.
- Fire Eel bites only at night, as on gameta and petitplanetwiki.net (PetitHub had any time).
- gameta's tile colours agree with the Common, Rare and Stellar rarity of every critter, and its seasons agree with ours.
- Kept as they were, with gameta disagreeing: the 4 fish under a waterfall (gameta: rivers), and 7 fish we list in lakes that gameta puts in rivers (Calico Koi, Golden Wonder Killifish, Giant Snakehead, Blackfin Pearlfish, Ropefish, Speckled Peacock Bass, Blue Neon Cichlid).
- Not added: Giant Bluefin Tuna (gameta: «Гигантский синий тунец», islets, at night). PetitHub lists it only as «Голубой тунец», the Bluefin Tuna's name.

## Data v8 — 2026-12-09

Journey milestones from gameta.gg's neighbor pages (English and Russian), used with the site's permission:

- 11 neighbors now have their Journey (was Isaki and Yunguo): Dorjelang, Harpeno, Heyu, Isaki, Manna, Medowlyn, Msafiri, Nerina, Rebella, Tika and Yunguo. Each has meeting, chats, neighbor requests, gifts and islet landings, plus a track of their own (e.g. Manna's Wing Chun sparring, Nerina's seaside recitals; Heyu has none), with names in English and Russian.
- Rewards are what the game gives: Footprints (100–400 a milestone, 2,600 in all) and Lucasprouts (10 for each track's last step, 50 in all), in the new `prize` field. The Fandom wiki's numbers (30–200, shown as Dough) are dropped: Isaki's and Yunguo's `reward` is now empty.
- Isaki's and Yunguo's milestones keep their ids, kinds and counts, so marked progress stays. Three of Isaki's titles follow gameta: Beetle Battle Initiate, Beetle Trainer, Master Battle Beetle Trainer.
- A neighbor's own track has its name in the new `track` field (e.g. "Crop Garden", «Огород»).
- No Journey: the 5 main-story characters (none in the game) and Frostia (not on gameta yet).
- Pictures: 48 critters (18 fish, 24 bugs, 6 shore dwellers) and 5 crops (Tomato, Pepper, Rice, Potato, Carrot) now show PetitHub's art. Their Fandom pictures had a coloured circle baked in (purple behind critters, teal behind crops) that looked like the Omnidex's Rare ring; the Fandom URL is dropped where PetitHub has one, and petitplanetwiki.net's (which has the same circle) stays as the last fallback. Neighbor pictures and icons are still Fandom's.
- Backup pictures from petitplanet.wiki (CC BY-NC-SA 4.0, a new `ppwk` image host between PetitHub and petitplanetwiki.net): its circle-free icon for 332 entries (137 of 138 fish, all bugs, shore dwellers and crops; Black Tilapia has none there). The app tries it when PetitHub's picture fails to load.

## Data v9 — 2026-12-09

Furniture, clothes and outfits from gameta.gg (English and Russian), used with the site's permission. Three new categories, none of which can be donated:

- `furniture`: 1,042 pieces. Type (Seating, Beds…) and kind, how to get it (Glenn's Goods, crafting, quests, gifts…), price and sell price in Dough, set (511 pieces in 44 sets), quality, size in squares, colors, materials, and whether it can be dyed.
- `clothes`: 763 items, hairstyles, eyes, brows and skin tones included. Type (Tops, Headwear…) and kind, how to get it, price with its currency (Dough, Footprint or Bazaar Jelly), outfit, quality, style, colors and material.
- `outfits`: 43 outfits. Their pieces as `pieces`, a list of `clothes.*` entry ids (223 in all), how to get them, quality, and an end date for the 4 that are limited.
- Quality is gameta's, in its Russian wording: Common, Uncommon, Rare, Stellar, Miracle (Среднее, Высокое, Редкое, Особое, Чудесное). Furniture pages give only the tile color, which maps to the same names.
- Pictures are gameta's. They are paths on the new `gameta` image host, which loads them through gameta's image resizer.
- How to get: the shop that sells a piece, as gameta's page names it. Four craftable pieces have a price but no named shop (Red Oak Cushioned Chair, Harvest Cart, Food Stall, Rustic Wooden Fence); they list "Shop" («Магазин») next to Crafting.
- Nothing published before changed.

## Data v10 — 2026-12-10

Flowers follow gameta.gg's flower pages (English and Russian), the live game, where the beta-era sources (PetitHub, petitplanetwiki.net) differ. Ids are unchanged, so owned flowers and logged pairs are kept.

- The Violet is the Stock: the species is now "Stock" («Фиалка» as before), and its colors are Purple Stock (was Violet Violet), Pink, Teal, Fuchsia, Primrose, Twilight and Nightstar Stock, and Dusty Stock (was Black Velvet Violet). gameta heads the kind's page with its first color, "Purple Stock".
- Four more English names: Pastel Pink Daisy (was Champagne Daisy), Alpenglow Moss Rose (was Pink Sunset), Amberglow Moss Rose (was Sunset) and Blue Ice Agapanthus (was Blue and White). Their `color` follows (Pastel Pink, Alpenglow…).
- One Russian name: «Бледно-розовый георгин» (was «Светло-розовый»), Pastel Pink Dwarf Dahlia. The other 92 Russian names already matched gameta's.
- Each flower's hair dye colors, in the new `dyes` field: one or two of white, red, pink, purple, blue, teal, green, yellow, orange, black (e.g. Black Velvet Lily: red and black; Pink Stock: purple).
- The hair dye chart, in `dye`: the 10 dye colors with names and swatches, the 45 mixes of two colors (e.g. red + teal = white hair), and how many flowers a dye takes (`amounts`): 30 common, 3 uncommon, 2 rare or 1 stellar flower (those that sell for 2, 12, 48 and 240 Dough).
- The 6 Petunias get a quality from their sell price: White, Red and Purple common, Lavender and Dawn uncommon, Sky Blue rare. The other 87 flowers' qualities already agreed with gameta's prices.

## Data v11 — 2026-12-10

The cookbook, from gameta.gg's dish pages (English and Russian), in the new `recipes` part of the catalog. Nothing published before changed: crop and critter prices are kept.

- 166 dishes in 6 books: Simple 53, Signature 43, Banquet 32 and Secret 26, which you learn, and Miracle Feasts 8 and Mysterious Dishes 4, which you come across. Miracle Feasts are "Found by chance" (from chef level 4, any dish of their kind can turn into one); Mysterious Dishes have "No set ingredients".
- For each dish: kind (Soup, Stew, Dessert…), cookware, gameta's rank 1–3, the chef level that discovers it, ingredients with counts and Premium or Prime tiers, the effect and its chance, taste, cooking time, energy, how many days it keeps, and mastery proficiency (per cook, per meal, daily cap). Pictures are gameta's.
- How to learn it: Shooting Stars, neighbor gifts (with the neighbors who give it), neighbor requests, quests, and discovering it yourself at a chef level. Nine neighbors' own Secret recipes and three birthday gifts are gifts from that neighbor; gameta's Russian titles for them were half English, so they read «Секретный рецепт: Юньго» and «Подарок на день рождения: Эльзасани».
- gameta names no way to learn 12 dishes: Glistening Fruit Pie, Celebration Cake, the Secret Grain Porridge, and the Homestyle, Rare and Dreamy Claypot Medley, Blend and Mixed Grill.
- The Secret Grain Porridge is its own dish, `grain-porridge-secret` (gameta's page `grain-porridge-2140101`), next to the Simple `grain-porridge`: its own picture, the Secret book, no way to learn it.
- 49 ingredients. 23 of their gameta pictures are plain white symbols (Fish, Fruit, Lobster…), marked `symbol` so the app can color them. 21 ingredients link to what you catch or grow, by name: crops of the same name, and the shore's lobsters, crabs (not hermit crabs) and sea urchins. Shrimp & Lobster takes both the 14 shrimp and the 15 lobsters.
- The 4 mastery levels: Beginner, Proficient (10 cooks, +10% price, batch cooking), Mastered (50, +15%, 10% ★★) and Perfect (100, +20%, 15% ★★).
- No dish sell prices: gameta took its base sell prices down on 10 Dec 2026.

## Data v12 — 2026-12-12

What fills the cookbook's category ingredients. Nothing published before changed: these ingredients had no items yet.

- Fruit, Vegetable and Grain take the crops of that kind, as gameta.gg's crop pages say ("Strawberry is a fruit crop"); petitplanetwiki.net's crops table agrees on all 17. Fruit: Melon, Passion Fruit, Pineapple, Strawberry, Dragon Fruit, Blueberry. Vegetable: Tomato, Pepper, Potato, Cabbage, Cucumber, Carrot, Eggplant, Garlic. Grain: Wheat, Rice, Corn.
- The color groups, from petitplanetwiki.net's crops table: Red Fruit Strawberry, Yellow Fruit Pineapple, Red Vegetable Tomato and Pepper, Green Vegetable Cabbage and Cucumber, Yellow Vegetable Carrot. The table gives no color for Blueberry, Dragon Fruit, Melon, Passion Fruit, Potato, Eggplant or Garlic yet, so Blue Fruit and Green Fruit have no items.
- Ingredients can now list other ingredients that count as them, in the new `members` field: Fruit takes the tree fruits Apple, Avocado, Cactus Fruit, Mango and Plum, and Vegetable takes Bamboo Shoot (petitplanetwiki.net's fruit page; gameta.gg's trees page lists the same fruit trees).
- Freshwater Fish takes the 72 fish of rivers and lakes, Saltwater Fish the 66 of the sea, by where gameta.gg says each lives. The catalog's habitats agree; gameta also places River Tonguesole and Dwarf Snakehead, which had no habitat, in rivers.
- Seafood, Shellfish, Mushroom, Meat, Egg, Milk, Produce and Flower still have no items: no source says what fills them.

## Data v13 — 2026-12-12

The missing parts of the cookbook's combined ingredients. Only `catches` of Sea Urchin and Shrimp & Lobster changed among what was published; everything else is added.

- Produce and Shrimp are now ingredients, though no dish asks for them alone: they are parts of Produce or Meat and Shrimp & Lobster, with those ingredients' pictures. 51 ingredients in all.
- Produce («Вегетарианская еда») takes Flower, Fruit, Grain, Mushroom and Vegetable, what gameta.gg's Vegetarian Dishes are made of.
- Produce or Meat also takes Crab, Egg, Fish, Milk, Sea Urchin, Seafood, Shellfish and Shrimp & Lobster, next to Produce and Meat. gameta's other languages name the slot "vegetarian food or a meat dish", and its Japanese name spells the second half out as meat, fish, dairy, eggs and sea urchin. Crab, Seafood, Shellfish and Shrimp & Lobster are there because gameta's Meat Dishes are made of them.
- Shrimp («Креветки») takes the 14 creatures named shrimp and Tiger Prawn, which petitplanetwiki.net lists as a shrimp. Shrimp & Lobster takes Tiger Prawn too (30 creatures, was 29).
- Sea Urchin also takes Fire Urchin and Stained Collector Urchin (5 creatures, was 3), as petitplanetwiki.net lists them and gameta.gg's Russian names say.

## Data v14 — 2026-12-14

One Russian spelling for each time and place, so the Omnidex filters no longer list the same choice twice. PetitHub, where these texts come from, spells some of them more than one way. English values and facts are unchanged; 8 entries changed.

- Any time: «Любое время» for Blue Neon Cichlid (was «Любое») and Four-Line Wrasse (was «Любое вермя»).
- Coast: «Прибрежье» for Red-Breasted Wrasse (was «Прибрежнье»).
- Mountain lake: «Горное озеро», as gameta.gg has it, for Golden Rainbow Trout, Obscure Pufferfish, Alligator Gar and Rainbow Shiner (was «Озеро в горах»).
- On trunks and branches: «На стволах и ветвях» for Veil Hook Moth (was «На стволах в ветвях»).

## Data v15 — 2026-12-14

- Burton's Mouthbrooder is «Астатотиляпия Бёртона» in Russian, as in the game (was «Астатотиляпия Буртона», from PetitHub).
- 16 more creatures take their Russian names from gameta.gg, which follows the game; the old ones came from PetitHub:
  - Peacock Sole: «Павлинья солея» (was «Леопардовая морская собака»)
  - Obscure Pufferfish: «Тёмноузорчатая рыба-собака» (was «Тёмноузорчатая-рыба собака»)
  - Aurora Swallowtail: «Парусник Авроры» (was «Поимка парусника Авроры»)
  - Leopard Gecko: «Пятнистый эублефар» (was «Солнечный пятнистый эублефар»)
  - Stinky Giant Mountain Ant: «Муравей Хаберера» (was «Вонючий гигантский горный муравей»)
  - Golden Wonder Killifish: «Золотая оризия» (was «Золотистая оризия»)
  - Langoustine: «Лангустин» (was «Омар»)
  - Purple Reef Lobster: «Фиолетовый рифовый омар» (was «Рифовый омар Дебелиуса»)
  - Pronghorn Spiny Lobster: «Волосатый лангуст» (was «Кистеносный лобстер»)
  - Blue Lobster: «Голубой лобстер» (was «Синий лобстер»)
  - Round Bald Crab: «Круглый лысый краб» (was «Круглый гладкий краб»)
  - Four-Line Wrasse: «Четырёхполосый губан» (was «Четырехполосый губан»)
  - Scarlet Skimmer: «Шафранка невольница» (was «Шафранка-невольница»)
  - Red-Line Torpedo Barb: «Краснолинейный барбус» (was «Краснолинейный Барбус»)
  - Kabuto Beetle: «Жук кабуто» (was «Жук Кабуто»), also among the gifts Isaki loves
  - Neptune Lobster: «Нептунов лобстер» (was «Нептунов Лобстер»)

## Data v16 — 2026-12-22

- A picture for each of a crop's five grades (Stunted, normal, Strange, Plump and Dreamcrown), for all 17 crops, from PetitHub. It's in the new `gradeImages` attribute, keyed like `gradePrices`. Older apps ignore it.

## Data v17 — 2026-12-24

- Giant Bluefin Tuna («Гигантский синий тунец», as gameta.gg names it) is a fish of its own, No. 121: islets, only at night, ★★★ 240 Dough, with its Omni-Gallery tasks. PetitHub lists it under the Bluefin Tuna's name and picture file name, so the two were one entry. 139 fish in all, and no number is missing.
- Bluefin Tuna (No. 23) is now only in the Sea Leap: Snow set. Its id is unchanged, so progress on it is kept.
- Saltwater Fish takes Giant Bluefin Tuna too.

## Data v18 — 2026-12-24

A neighbor's loved gift now has the Russian name of the item or dish it is. 16 names changed, nothing else:

- 8 loved gifts had no Russian name. Dorjelang: Тушёный кордицепс, Шляпная коробка «Парящее облако», Сказочная тарелка-ассорти морепродуктов и моллюсков. Frostia: Бальное платье «Звёздная страна», Пирог с карамелизованными фруктами, Книга о звёздах и перо. Nerina: Морской йогурт, Концертный смокинг «Легато».
- 3 had another item's name. Harpeno: Carapulcra Stew is Карапулькра (was Телескоп звездочёта), Harborlight Charging Bookcase is Книжный шкаф с зарядкой «Гавань света» (was Карапулькра). Tika: Avocuddle Experimental Planter Box is Набор для экспериментов «Авокадовость» (was «Фруктовая фиеста»).
- 5 are now spelled as in the Omnidex and the cookbook: Harpeno's Зарядный столб, Isaki's Рисовая булочка кабуто, Heyu's Жаровня для чаепития «Блаженная нега», Medowlyn's Халат «Сонная луна», Tika's Модные черные очки «Кошачий глаз».
- Nerina's Seaside Serenade Music Stand still has no Russian name: it isn't in the catalog as an item.

## Data v19 — 2026-12-25

- The six shades every hair color of the flower dye comes in, from gameta.gg: 60 in all, in the new `shades` list of each dye color. Nothing else changed, and older apps ignore it.

## Data v20 — 2026-12-30

New fields only, no published value changed. Older apps ignore the first and the last; furniture's crafting costs show on its page in every version.

- **Easy gifts** (`easyGifts` of a neighbor): one to four gifts for each of the 12 neighbors who take gifts, with how to get them, which of their tastes each one meets, and whether they love it. From PetitPlanet.ink's picture "Low-effort gifts for each Neighbor" (29 December 2026), checked against the tastes, recipes and crafting costs here. Frostia and Nerina aren't in the picture: theirs are flowers and butterflies that fit what they like.
- **Crafting costs** (`craft` of a piece of furniture), from gameta.gg: 272 pieces, such as 5 Stone and 5 Broken Wood for the Bright Skies Tea Set. 24 more can be crafted, but gameta doesn't say from what. The Russian name of Dracaena Wood is a translation.
- **Every type of a dish** (`types`), from gameta.gg: 165 dishes, 58 of them with two. Catch of the Day Soup is a Meat Dish and a Soup; `type` still holds one of them.

## Data v21 — 2026-12-30

- Elsasani has a picture again. The Fandom wiki renamed the file, and the old link stopped working. Nothing else changed.
