# Changelog

What changed in each version of Adanos Engine for Gothic 3, newest first. Downloads are on the
[Releases](https://github.com/RealBercik/Adanos-Engine-for-Gothic-3/releases) page and on
[Nexus Mods](https://www.nexusmods.com/gothic3/mods/120). Versions before 1.0.0 were private test
builds.

## 1.0.6 (2026-12-04)

### Quests

- Nordmar's ancestor altars (the runed pedestals) can be used, so the ancestor stones can be delivered and those quests finished.
- In Cape Dun, Urkrass paces his warehouse and picks a new spot every few minutes, as in the original, so Seruk's golden goblets can be taken unseen.

### Graphics

- On Windows 10 the game brings its own DirectX 12 runtime (Agility SDK), so shaders build with the modern compiler; before, the first start could spend minutes compiling them the old way.

### Controls

- Two new rows on the Controls page: Mouse Acceleration (Off keeps Windows' pointer acceleration off while the game is in front, and gives it back behind another window, on quitting or after a crash) and Zoom When Running (off keeps the camera's distance and view at any speed).
- Quick Loot is a row on the Game page (on by default), kept in Adanos' own Settings.ini; a QuickLoot line a mod manager wrote into ge3.ini no longer turns it off.
- A jump pressed during an action or with a page open no longer fires when it ends.

### Combat

- The hero can walk off a sword swing once its blow has landed, as in the original, instead of standing through the whole recover.
- The bow's shot plays the original's chain: the hero lowers the bow, reaches for the next arrow and nocks it, and his hand stays empty in between. The crossbow does the same with its bolts.
- Bows and crossbows aim up and down: drawing, shooting and reloading follow where the hero aims.
- The bowstring's creak stops when an archer lowers the bow, sheathes, is knocked down or dies mid-draw.
- The Flame Sword spell plays its own cast, then the sword appearing in his hand.
- Quick attacks no longer play a recover the original leaves out, and every swing ends in the right pose.
- No power attacks or parades while swimming; reaching water or a slide, or falling, ends a swing, parade, aim or cast.
- A blow that knocks a fighter onto the backside first plays the fall with the weapon in hand, then the sit-up, as in the original.
- Telekinesis and Open Locks focus the item or object they will take (name shown, within 10 m), and the spell goes at it.
- Getting up from a seat with the attack button no longer also swings; walking to a bench or anvil no longer leaves phantom clicks behind.

### Movement

- Drinking from a barrel, sitting down at a campfire and other uses blend from pose to pose and back to standing instead of snapping at the end.
- With a torch, bow, crossbow or spell in hand the hero sneaks in that stance's own sneak.
- Putting the weapons away in the middle of a switch no longer draws the new ones afterwards, and a draw no longer breaks off on a bump in the ground.

### World

- Creatures sleep in their sleep hours, lying down at their spot: shadowbeasts by day, wolves, sabertooths and rippers before dawn, scavengers, boars, bison and rhinos at night. Before, they only stood still.
- When a group calls for help, its fighters run in from the edge of view with weapons drawn, once; at Cape Dun's liberation the attackers no longer appear right beside the hero.

### Items

- The Al Shedim teleport stone, the Ben Sala teleport spell and the weapon pack are the game's real items, not editor leftovers of the same name.

### Sound

- A new Voice language row on the audio page offers every voice pack in the Data folder, on the title menu too; the pick is kept in Settings.ini and speaks from the next line.
- Music changes between pieces take the right transition, and a change that cuts into another no longer brings the old piece back to full volume.
- Minimised in game, the world's sounds fade out as in the game menu.
- A sound device lost or missing on the title menu is found again.
- Conversation and NPC voices load on their own channels instead of the music's.

### Interface

- The main menu warns when Gothic 3 is not patch 1.75 (the game still runs).

### Mods

- Orc and creature mods made with the modkit draw right: shadowbeasts, black trolls and orc shaman parts are no longer white, a missing material falls back to its texture, broken normals are rebuilt, and items in a mod's own template folders load with their icons.
- When a mod replaces one of the game's items, the mod's version wins, with its own mesh and effects.
- Item icons saved as 32-bit TGA without alpha show instead of drawing invisible.

### Cheats

- Marvin mode's spawn makes any creature of the world (spawn scavenger, spawn bloodfly), not only summons.
- The Marvin mode on/off notice is in the game's text language.

## 1.0.5 (2026-12-03)

### Controls

- The movement keys go by the camera, as in the original: the hero moves the way the keys point from the camera, whatever he faces, and changes direction at once (A to D no longer stops him first).
- A quick click between two game ticks still swings the weapon.

### Combat

- The hero cries out when he is hurt or knocked over; in an animal's body he gives that animal's cry.
- NPCs that must not die (story characters) take at most 30 from a melee blow, as in the original.
- Fire and ice area spells set targets burning and freezing.
- The staff's magic parade covers the whole front, and resist perks no longer protect the hero in an animal's body.
- Attack and jump presses held through a stagger act as it ends; clicks made while frozen no longer swing when the hero thaws.
- Every arena bout starts with the opponent at full health, rematches too.

### Movement

- The hero runs faster downhill and slower uphill; on a slide he plays the sliding pose, turns down the slope and can jump out after a moment. NPCs also slow on steep paths.
- The hero plays the original's idles: the fidgets standing unarmed, the weapon idles, and the block and sneak idles.

### Items

- Taking, eating and drinking keep their animations on uneven ground or against a wall; before, the item was sometimes taken at once or a drink missed.
- A right click with the weapons away takes an item off the ground at once, without kneeling. Use still plays the take. (`QuickLoot=false` in Settings.ini turns it off.)
- An equipped item is split out of its stack, and new items never join a worn one. With the dual-wield perk, two swords of a kind can be worn as a pair.
- Unique chests hand out their treasure cheapest first, as in the original: the first ones give the Assassin's Dagger, not an end-game weapon.

### Interface

- The inventory, spell book, documents, skills and quest pages keep the compass and the health, endurance and mana bars on screen, as in the original.

### Mods

- A texture mod that puts a flat texture where a cube map is expected (or the reverse) no longer stops the world from loading.

## 1.0.4 (2026-12-02)

### Quests

- In Cape Dun, Urkrass talks about Wenzel's belongings, so the fire mage cup can be bought from him. Other conversations that ask what an NPC carries work the same way.
- Harek no longer walks to Gamal's tent on his own as soon as the quest starts; he joins the hero through his own conversation, as in the original.

### Items

- Armours that share a body show their own texture: rebel armour no longer looks like the orc mercenary armour, nor light rebel armour like the leather garb.

### Combat

- The bowstring creaks as the hero or an archer draws a bow.

### NPCs

- Arena fighters run to the arena instead of walking.

### Interface

- A locked perk shows what learning it requires (attributes and the perk before it), as in the original.
- Quest rewards that raise an attribute show the hero's new total; lessons and gifts of hit points, stamina and mana show the new maximum.

### Graphics

- Vengard no longer turns blue with the light probes or ray-traced lighting on.

### Mods

- Hero head mods made with the modkit load instead of stopping a new game.

## 1.0.3 (2026-12-02)

### World

- The low evening sun no longer shines through rocks and cliffs: they cast their shadows from every side, and the near shadows stay sharp until the sun has set.

### Installation

- The download is now a .7z archive, about half the size of the old zip. Windows 11 opens it by itself; on Windows 10 use [7-Zip](https://www.7-zip.org).

## 1.0.2 (2026-12-02)

### Combat

- Creature attacks poison, disease, burn and freeze as in the original: bloodflies, swamp lurkers and the scorpion king poison; zombies, rippers and varans spread disease; fire varans and fire golems burn; ice golems freeze. The hero's own animal forms bite the same way, and creatures' blows do it to other NPCs too.
- A second one-handed weapon goes into the left hand only with the dual-wield perk; without it, the new weapon replaces the one on the back.

### World

- The sun is up from 06:00 to 22:00, as in the original, so nights are shorter.

### NPCs

- Sleepers woken on a sloping mat or bed stand up straight instead of leaning.

### Play

- With a torch in hand, the hero can pick things up, open chests and loot bodies without putting the torch away.

## 1.0.1 (2026-12-01)

- The loading screen shows Adanos's own pictures of the world in its picture frame: four of fourteen, picked at random each time, a new one at every quarter of the bar.

## 1.0.0 (2026-12-01)

The first public release.

### The ending

- The holy fire in Innos's temple can be used, so the fire mage cups can be blessed.
- The epilogue pauses the game and quiets the world while its pictures show; after the credits the game returns to the main menu instead of closing.
- The credits open with two pages of Adanos's own before the original's credits videos, fading in and out and fitting any screen.
- Xardas fights back when the hero attacks him, and so do the hero's allies (Gorn, Diego, Milten, Lee and the rest) when struck twice. Xardas dies rather than being knocked out, as in the original.

### Combat

- Arrows and spells hit the animated body, not just an invisible capsule: a leaping wolf, a lizard's tail and legs can all be hit.
- When a held block runs out (it lasts 2.5 s with the Community Patch A.I., as in the original), the hero visibly lowers his guard, so a hit after that no longer looks like it went through the block.
- Packs keep their places around the hero: no longer does a fresh attacker step in every time one is pushed back.
- The hero recovers from a stagger as quickly as in the original.
- NPCs hit from the front stagger back facing their attacker instead of turning away.
- A deadly fall slams the body down, and bodies killed mid-move keep their momentum.
- A beaten duel opponent (Topork) still talks to the hero and gives the reward.
- Two blades drawn together make one sound.

### NPCs and followers

- Followers get past a character standing in their way.
- Struck while seated or in bed, NPCs get up properly and fight armed.
- Follower names show in blue only while they follow the hero.

### Play

- The hero walks to a chest every time it is clicked.
- Lock picking sounds and the "Lockpick used" message wait until the hero kneels.
- Gold in a body or chest is a tile in the loot list.
- The hero stops gesturing when a conversation ends, and the HUD stays hidden for the whole conversation.
- Save titles count within the current playthrough.
- Picked-up weapons no longer move the one the hero carries; a dropped shield gets its quick slot back.
- The Kap Dun lighthouse stairs can be climbed by NPCs and followers.
- The hero's own lunges cross small steps and logs instead of stopping.
- Teleport stones' clouds and glow last until the teleport happens.

### Menus and display

- The main menu shows "Adanos Engine", the version and the engine's icon in its bottom-right corner.
- Game messages wait while the Esc menu is open; "Game Saved" shows once it closes.
- The mouse pointer stays captured after Alt+Tab in fullscreen.
- Torch shadows fade out on Ultra instead of vanishing, and sitting down or getting up never flashes a frame.
- Sharper near shadows.

### Crashes and installation

- The crash dialog says plainly when Windows ran out of memory.
- Every download includes the Visual C++ runtime, so AMD FSR works on a fresh Windows.
- The download carries a short list of third-party licences (THIRD_PARTY_NOTICES.txt).
- Adanos is now closed-source freeware: see [LICENSE](LICENSE), also in the download.
