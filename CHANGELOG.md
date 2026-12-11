# Changelog

---

## [3.2.0]

### Added
- Five new structures: the Crimson Manor, the Warped Citadel, the Warped Tower, the Crimson Library and the Giant Ribcage
  ![Crimson Manor](https://i.moogsmods.com/images/52d04387ac1d4530ae00ae12a943c748.png)
  ![Warped Citadel](https://i.moogsmods.com/images/121b7b7f9e0342f79caa9ae23b2db755.png)
  ![Warped Tower](https://i.moogsmods.com/images/9c536313f20f4c868b799dbb877942b2.png)
- The Hanging Spire, an upside-down deepslate tower that hangs from the ceilings of the Nether's tallest caverns, guarded by blazes and wither skeletons
  ![Hanging Spire](https://i.moogsmods.com/images/e58ce26355ac48d2875d22846c4dc41f.png)
- Nether chests can hold maps to the Giant Skull, the Train, the Copper Tower, the Nether Tower and the arenas
- Advancements for finding the Arena, dragon hoards, Hanging Spires, giant bones and fungus landmarks, with a challenge for touring them all
- The crimson forge, crimson lava well, large house and warped house now generate on 1.20

### Changed
- On new installs the mega fortress now replaces the vanilla nether fortress. You can turn this off in Moog's Structure Lib's config
- The mega fortress is moving to its own mod, Moog's Fortress Reimagined. Once you install it, this mod's mega fortress turns off by itself, and a later update will remove it from here
- Structures sit in the ground much more naturally instead of cutting square holes
  ![Terrain adaptation around a Nether structure](https://i.moogsmods.com/images/272f913f8a9e4cd8a0f97aea191297ab.png)
  ![Terrain adaptation around a Nether structure](https://i.moogsmods.com/images/9b2a2e9dac2d4493bd64d276306e852f.png)
- The Nether Tower now only stands in lava lakes, raised on pillars to the lake floor
- Now requires Moog's Structure Lib 4.1.0 or newer

### Fixed
- The mod loads on NeoForge 1.20.5 again
- Bridges now only generate over lava lakes, spread across the Nether instead of in clusters
- Lots of small fixes to mobs, armour stands, chests and how structures look

---

## [3.1.0] - 2026-09-15

### Added
- Optional setting to replace the vanilla nether fortress with the mega fortress. It is off by default and can be toggled from the Moogs Structures config (in game, or in the config file). Changes apply when you reload the world.
  - While it is on, the mega fortress counts as a nether fortress: the "A Terrible Fortress" advancement, wither skeleton and blaze spawning on nether bricks, `/locate` and other mods' fortress checks all work inside it.
  - The mega fortress generates about as often as the vanilla fortress would have while it is replacing it, instead of at its usual rarity.
  - Its common chests use the vanilla nether fortress loot so items other mods add to fortress chests still show up.
- Each structure in the Moog's Structures config screen now has a preview button.

### Fixed
- The chains that the mega fortresses upper walkways are hanging from no longer have missing sections.
- Paintings and item frames no longer disappear from the mega fortress and the dragon arena on certain mc versions.
- The mega fortress's painting now displays properly on every supported version, and has become
  a collage of smaller paintings rather than a single large one.
- The large arena's vaults now give their intended rewards instead of generic trial chamber loot.
- Enchanted books in the fortress library are now actually enchanted.
- Armour found in the ruined fortress chests is now enchanted as intended.
- The arena bowman and the pit vanguard no longer wear damaged armour.
- The spawners in the medium houses were doing nothing and now spawn piglins as intended
- Spawners in the large house and the nether brick ruins now draw from a mix of mobs
  instead of always spawning the same one
- Chests and barrels that gave identical loot in every world now roll their loot properly
- The large crossing and the lower walkways in the mega fortress are no longer cut short
  when they run into terrain
- Every structure has been rebuilt for each Minecraft version it supports, fixing a range of
  small visual and loading problems.

### Changed
- Now requires Moog's Structure Lib **v3.3.0** or newer.

---

## 3.0.0-alpha.2 — 2026-06-03

### Fixed
- Accept MSL alpha versions in dependency constraint. Previously MNS required MSL `>=3.0.0` which rejected `3.0.0-alpha.X` per semver pre-release ordering, causing a Fabric Loader incompatibility error at startup. Constraint relaxed to `>=3.0.0-alpha.1`.

---

## [3.0.0] - 2026-06-22

### Added
- **Mega Fortress** - A massive new nether fortress made up of 138 pieces and packed with loot, mobs and traps. This is our best structure yet across all Moogs structure mods! The mega fortress is made up of various towers with dungeons hidden beneath the lava. Bridges stretch out in all directions with stairs and towers leading to a second floor suspended from the roof with chains.
- **Dragon Arena** - A dragon skeleton sitting in lava lakes. Here you will find the most challenging mobs from the 3 new arenas and therefore, the best loot.
- **Large Arena** - A combat focused arena that is mostly buried beneath the surface. Here you will find plenty of spawners, vaults and trial spawners.
- **Small Arena** - While the easiest of the 3 arenas, don't take it lightly. There are still powerful mobs here protecting loot that's worth the visit.

Good luck!

### Changed
- Now requires Moog's Structure Lib **v3.0.0** or newer.
- Polished `mega_fortress` upper and staircase NBT pieces (re-saves with content tweaks); chain pillars lengthened so they reach the nether roof.

### Fixed
- MSL alpha versions accepted in the dependency constraint (`>=3.0.0-alpha.1`); previously the `>=3.0.0` constraint rejected MSL pre-releases per semver pre-release ordering, causing a Fabric Loader incompatibility at startup.

![collage (36)-min](https://pub-24a4e0e7ea8544a5b6f73c3a23512589.r2.dev/images/406afce8fbaa486584f5ee0567f876c3.png)
![collage (37)-min](https://pub-24a4e0e7ea8544a5b6f73c3a23512589.r2.dev/images/0c5cae1f11754bee9070818529c13564.png)
![collage (38)-min](https://pub-24a4e0e7ea8544a5b6f73c3a23512589.r2.dev/images/6fbdb09b7f374a5a94aa7465f75daf81.png)
![collage (35)-min](https://pub-24a4e0e7ea8544a5b6f73c3a23512589.r2.dev/images/f48ba0457ad64a54b4b455975212f55e.png)
![collage (34)-min](https://pub-24a4e0e7ea8544a5b6f73c3a23512589.r2.dev/images/32415571d8a4419d8752aa788b3567f8.png)
![collage (33)-min](https://pub-24a4e0e7ea8544a5b6f73c3a23512589.r2.dev/images/5602760798df44fd8d39a8eb63a431c7.png)

---

## [2.0.4] - 2026-05-06

### Added
- Empty barrels in nether structures now contain loot
- Structures now spawn in modded nether biomes on Fabric and NeoForge.
- Added direct support for Better Nether and Incendium biomes.

### Changed
- Improved terrain blending for larger structures.

### Fixed
- Fixed very small nether brick ruins not generating correctly due to a misconfigured template pool.
- Replaced 1.21 blocks that don't exist in 1.20: copper trapdoors → iron trapdoors, crafter → crafting table, waxed oxidized copper bulb → shroomlight.

---

## [2.0.3] - 2024-01-12

### Added
- Added new structures.
  ![alt text](https://i.imgur.com/WRHKrER.jpeg)

  **Bridges:**
  - bridge_1
  - bridge_2
  - bridge_3
  - bridge_4
  - bridge_5
  - bridge_6

---
