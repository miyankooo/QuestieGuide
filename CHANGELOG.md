# Changelog

## [1.1.1](https://github.com/miyankooo/QuestieGuide/compare/v1.1.0...v1.1.1) (2026-12-17)


### Bug Fixes

* get QuestieDB through GetLibQuestieDB with contract 6, reading the LibQuestieDB global only on a QuestieDB before 1.1.12 ([5b7aa31](https://github.com/miyankooo/QuestieGuide/commit/5b7aa31293194624d527b01baf6a5db162e165c2)), closes [#3](https://github.com/miyankooo/QuestieGuide/issues/3)

## [1.1.0](https://github.com/miyankooo/QuestieGuide/compare/v1.0.0...v1.1.0) (2026-11-19)


### Features

* Click a quest to set the game's own map pin at its giver, with a chat line that links the pin ([8725a9b](https://github.com/miyankooo/QuestieGuide/commit/8725a9b0741fb4e3690385ffb6c07f71db5fa0d5))
* Completed Quests is now Ready for Turn-In, the game's own wording ([8725a9b](https://github.com/miyankooo/QuestieGuide/commit/8725a9b0741fb4e3690385ffb6c07f71db5fa0d5))
* Every quest tooltip says what a click does, and a quest's right-click menu offers Set Map Pin ([8725a9b](https://github.com/miyankooo/QuestieGuide/commit/8725a9b0741fb4e3690385ffb6c07f71db5fa0d5))
* The zone you stand in comes first, and class and profession quests get their own section, as in the quest log ([8725a9b](https://github.com/miyankooo/QuestieGuide/commit/8725a9b0741fb4e3690385ffb6c07f71db5fa0d5))


### Bug Fixes

* Quests that start at an object, such as a wanted poster, get a pin and the object's name ([8725a9b](https://github.com/miyankooo/QuestieGuide/commit/8725a9b0741fb4e3690385ffb6c07f71db5fa0d5))
* Quests that start from an item name the item instead of Quest Item ([8725a9b](https://github.com/miyankooo/QuestieGuide/commit/8725a9b0741fb4e3690385ffb6c07f71db5fa0d5))
* The giver is the one for your faction, so a quest both sides can take no longer points at the other side's NPC ([8725a9b](https://github.com/miyankooo/QuestieGuide/commit/8725a9b0741fb4e3690385ffb6c07f71db5fa0d5))

## 1.0.0 (2026-11-18)


### Features

* /qg, a key binding, the minimap button and the addon menu open the window ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* A chat line points out new quests when you level up, and the quests a dungeon still holds when you enter it ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* A Next banner names the best zone for your next trip ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* A quest behind a missing pre-quest shows the chain that unlocks it, and a click jumps to the step you can do now ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* A welcome line, a tip at Filter, tooltips, /qg help and /qg intro show new players around ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* Click a quest to open the map at its giver with a waypoint, or Shift-click to link it in chat ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* Each quest shows only the status that matters, such as In Questlog or Missing Pre-Quest ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* Each zone shows its quest count and trip XP, follow-up quests that unlock along the way included ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* Item tooltips name the quests an item is for ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* Lists every quest you can pick up now, grouped by zone and rated by the XP of one trip ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* Quests ready to turn in sit at the top, grouped by where you hand them in ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* Reads QuestieDB, Questie's quest database, so Questie itself is not needed ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* Search finds a quest, zone or NPC, and one Filter menu sets quest types, level range and sorting ([14b4e86](https://github.com/miyankooo/QuestieGuide/commit/14b4e86022c22ddd22530d99377bbd5387b655ef))
* Zones head on the Statistics list's collapse bar, with Starts Here and Starts Elsewhere as categories inside them ([56a12d7](https://github.com/miyankooo/QuestieGuide/commit/56a12d7b2c2944eaefdd16d26b2fd6579553ce9a))


### Bug Fixes

* Clicking a quest in your log focuses it, so the objective tracker no longer errors in combat ([8fa332f](https://github.com/miyankooo/QuestieGuide/commit/8fa332f7f2b45093ff3ed1d9a7e9e26adcb59079))
