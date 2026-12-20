# Changelog

What changed in each version of Adanos Engine for Gothic 3, newest first. Downloads are on the
[Releases](https://github.com/RealBercik/Adanos-Engine-for-Gothic-3/releases) page and on
[Nexus Mods](https://www.nexusmods.com/gothic3/mods/120). Versions before 1.0.0 were private test
builds.

## 1.3.1 (2026-12-20) - NVIDIA Update

Small holiday update. I got my hands on an RTX 50 series card over the break, so I finally had the chance to test DLSS and the other NVIDIA features myself. I found a few problems and fixed them. Enjoy, and see you in 2027! 🙂

### NVIDIA

- Added DLSS Ray Reconstruction for RTX cards. With path tracing or ray-traced lighting on, the image is cleaner and flickers less. It shows up in Options > Ray Tracing once DLSS is your upscaler.
- NVIDIA Reflex is now on whenever you use DLSS, so the controls feel more responsive.
- DLSS Frame Generation runs a bit lighter.
- Fixed a crash, or Frame Generation refusing to start, when you turn DLSS Frame Generation on during play.
- Fixed rare lighting glitches that could get stuck on screen.
- The performance overlay now shows the right CPU time.

### Fixes

- Fixed a crash in big fights, like the battle for Montera.
- Enemies no longer disappear during town fights.
- NPCs no longer vanish after a fight during a town revolution.
- The crash log is no longer lost when you restart the game after a crash.

## 1.3.0 (2026-12-17) - Last Update of the Year

Today's 1.3 release is the final update for the year. It's been just over two weeks since 1.0 launched on December 1st, and what a ride it has been: 12 updates, over 150 closed GitHub issues, and countless other fixes caught by testers, friends, and myself. Seeing download numbers climb, watching full vanilla runs roll credits, and seeing players run 50+ mod stacks for hours has been incredible. Huge thanks to everyone who sent logs, saves, and screenshots. The community support has been unreal, and most of these fixes wouldn't have happened without you.

Between 1.0 and 1.3, the focus was making the entire game solid and fun from start to finish. I cleared out notorious quest blockers, improved combat timing and feel, and brought NPC behaviour closer to the original. I also added eating and drinking on the move, smoother menus, Traditional Chinese support, and texture streaming for lower-VRAM cards, alongside Update Pack compatibility and initial support for Content Pack, Quest Pack, and LTM.

1.3 caps off the year with a major visual and animation upgrade, adding 3D parallax depth with a new Surface Detail option, improved reflections on metal, water, and wet ground, much better eyes, joints, and foot placement on slopes, and overhauled weather effects.

The response from both players and the media has been overwhelming and beyond anything I imagined. Thank you for all the bug reports, suggestions, videos, and streams. After more than three months of non-stop work, I'm taking a well-earned break and will be back next year. I won't spoil the details just yet, but the plans for 2027 are super exciting and will push the Gothic 3 platform to whole new levels.

Have an amazing Christmas break, and see you in 2027!

### Highlights

- Better forest performance: Trees render about 3x faster, giving you more FPS in dense woods.
- New Parallax Offset option: Bricks, cracks, and bumps look 3D up close with their own shadows. Set to High by default in Options > Graphics, lower or disable it if you need more speed.
- Improved reflections: Metal, water, and wet ground now reflect the actual world around them, not just the sky (requires Light probes and a ray-tracing GPU).
- More natural character movement: Added dual-quaternion skinning. Elbows, wrists, and shoulders no longer look pinched or twisted when they bend.
- Improved eye rendering: Eyes are wet, shiny, and catch the light from the sun and torches.
- Better foot placement: The hero's feet now plant properly on slopes and rock edges instead of floating in the air.
- Improved fog: Torches, campfires, and lit windows have a soft glow in the fog. Houses no longer fill with grey fog during storms and stay dark inside on foggy days.
- Overhauled sandstorms: Dust has depth, rolls with the wind, and thickens in gusts. Sand blows off the dunes, and the sun shows as a pale disc through it.
- Overhauled snowstorms: Storms gust and whiten out, snow blows across the ground and off ridges, and you can see your breath in the cold of Nordmar.
- Shorter rain showers: Rain lasts a few hours instead of days (like the original game) and waits for clouds before starting.

### Graphics

- Crystals glow softer with a paler colour, a slow shimmer, and small sparkles as you walk past.
- Sunlight shining through glass windows now casts the window's pattern and colour onto the floor instead of a plain white patch.
- Puddles and the sea sparkle brighter in the sun.
- Water in caves is no longer bright blue in the dark.
- Ray-traced lighting and reflections now show the ground's real colours.
- Fixed mountainsides glowing in morning fog while in shadow.
- Fixed black patches on tree trunks when Light probes are enabled.
- Fixed the screen going black in thick fog in certain areas.
- Fixed dark dots appearing around leaves in bright fog.
- Fixed fires inside huts lighting up the fog outside.

### Combat

- Two-handed weapons, staffs, and halberds can now do heavy blows while blocking.
- In melee, looking at another enemy now switches your target to them.
- Dual-wielding power attacks now hit with both blades.
- Releasing a dual-wielding power attack early spins a quick whirl, just like the original game.
- When the hero is tired, a whirl becomes a normal attack, like the original game.
- Quickly tapping a power spell always casts the normal version, even right after a previous cast.
- Guards now fight with their halberds, and NPCs with crossbows actually shoot bolts.
- With the Assassin perk, the sneak stab works on friendly NPCs again.
- Companions hit harder: like the hero, they deal their weapon's damage plus half their strength.
- Arrows, bolts, and spells no longer stop in mid-air next to campfires.

### World

- At the start of a new game, Diego, Gorn, and Milten are in the fight instead of sitting at the campfire.
- NPCs who lead you somewhere now stick to the roads (like the original game). For example, Rufus no longer cuts straight across the hills from Montera to Okara.
- Guards finish talking before attacking when they refuse your excuse or bribe.
- Orcs no longer get up from behind their beds.
- Guards keep their halberds in hand while talking to you.
- NPCs now tell you to stop your magic when you hold a spell, instead of telling you to put your weapon away.
- The hero puts the teleport stone away after teleporting.
- When putting his staff away, the hero keeps it in his left hand, and no longer moves it to his back first when switching hands. This still needs visual improvement.

### Interface

- Settings pages now scroll when their options don't fit on screen.
- The Feedback Effect option (the low-health screen effect) moved to the Game page.

### Other

- Fixed fight music getting stuck with Marvin mode on after opening the map while sprinting.

### Mods

- Fixed a mod with a missing model file crashing the game before the menu.
- Fixed NPCs from some mods not appearing due to minor file errors.
- Fixed some mod characters (such as pirates) not showing up.
- Fixed some LTM characters having their heads upside down under their feet.

## 1.2.2 (2026-12-14)

### Fixes

- Praying at a shrine offers the god's lessons again.
- The torch no longer disappears from the hero's hand while he carries a two-handed weapon on his back.

## 1.2.1 (2026-12-14)

### Security note

- Scammers have been posting on GitHub Issues asking people to run scripts in PowerShell. Never do this! I will never ask you to run anything in the command line, and you should not run scripts from other people. I am sad to spend time moderating these pages instead of working on the game, so please watch out for these people.

### Highlights

- Fixed a nasty game freeze with DLSS Frame Generation. I don't have an NVIDIA GPU to test with at the moment, so please report any problems and send your logs on GitHub.
- TAA ghosting, especially in the dark, has been an issue since day one. It is now much improved.

### Quests

- If you kill Fabio without picking his pocket, his body now has the key to Vatras' cell, so you can still free Vatras. This also works in saves where he is already dead.
- Lago's Nomads further away from the fight now run to join it.

### Graphics

- Textures no longer turn blurry after teleporting or sleeping on graphics cards with 4 GB of video memory.
- Spider webs in caves and temples no longer glow.
- The hanged man near Gotha no longer swings through the road sign nailed to him.

### Stability

- Possible fix for clicks not working after Alt+Tab when Windows shows the game as "not responding". If it still happens, please send your viewer.log: it now records more about the problem.

### Combat

- Fist blows only hit the character you actually touch.
- The bow crosshair is centred again, on where the arrow goes.

### Movement and actions

- You can sit on thrones.
- Your torch is put away before you sit down, sleep, use a campfire or work at a station.
- Once you choose an object to use, nothing else takes the focus on the way.
- NPCs at a campfire are easier to focus than the campfire.
- Shrines and millstones no longer stay unusable for a few seconds if you walk away before using them.

### Interface

- The documents page shows its tabs in the original order and remembers the last map you opened.

### Mods

- Mods that change templates now also change the objects and creatures already placed in the world.

## 1.2.0 (2026-12-13)

### Highlights

- Initial support for the Content Pack, the Quest Pack and LTM. Mod objects have collision, mod creatures load and animate, and mod textures, interface art, spells and teleport stones work.
- Textures are streamed: each texture loads at the detail its distance needs, within your graphics card's memory. This helps cards with less video memory and large texture mods.
- New Texture Quality option in Options > Graphics > Detail (Low to Ultra, default Ultra).
- Number of changes under the hood which didn't make it to 1.0. They lay foundations for future new modding support. More information coming soon!
- About 400 MB less system memory used, and slightly faster GPU frame times.
- Added Traditional Chinese. Text now displays and wraps correctly. The engine's menus are translated into Chinese, Czech and Hungarian.
- Lock Target now locks the enemy you are looking at. New Lock Range option on the Controls page (default 15 m).

### Quests

- Bram and other hunters and guides return to their routine when their quest ends.
- An NPC set on fire and then knocked out no longer dies without counting as a kill. This could block Gelford's patrol quests at Reddock.
- The emaciated slave can be handed in at Lago's mine.
- Bram's book on arrows teaches Make Sharp Arrows.
- The diary shows NPC names instead of internal IDs.

### Combat

- Arrows and bolts can kill any NPC, as in the original.
- Blocking starts as fast as in the original. Fist and animal hits land at the original timing.
- Enemies standing next to friendly or neutral NPCs can be targeted.
- Frozen NPCs and the hero thaw when hit or knocked down.
- NPCs killed by your poison count as your kills. Knocking out a poisoned NPC ends the poison.
- Changing arrows from a quick slot with the bow drawn nocks the new arrows.
- NPCs killed by a melee hit fall in the direction of the swing.

### Movement and actions

- Direction can be changed instantly in mid-air, as in the original.
- Jumping with a weapon drawn plays the normal jump instead of one that looks like an attack, as in the original.
- Mouse wheel zoom-in now eases in, like zoom-out.
- You walk to a shrine statue and kneel before praying. After choosing a god, other gods' shrines refuse you.
- The torch is put away automatically to pray or lift a millstone. You can eat and drink while holding a torch.
- The hero stands on the floor at all ore veins. With Quick Loot on, right click mines a vein instantly.
- The lowest rooms of the Adanos temple west of Ben Sala can be reached.

### NPCs

- NPCs with the same name, such as the two rebel traders, keep separate trade and dialogue states.
- Creatures in caves no longer detect you on the ground above.
- NPC idle fidgets happen as often as in the original, with fewer sneezes.
- NPCs no longer talk over their own lines.
- Companions no longer draw weapons when you hold a teleport stone.

### Items

- Theft counts as in the original: one per stack taken from a chest. Looting bodies is not theft.
- Armour, helmets, amulets and rings can be equipped from quick slots.
- Forged weapons show their reduced strength requirement.
- Trophies can be taken from bodies killed before you learned the perk.
- Small items next to tables and statues are easier to focus.

### Interface

- Dialogue lines are skipped with right click, Enter, F or the controller, no longer with left click.
- Only one dialogue topic is highlighted at a time.
- The subtitle bar fades in and out.
- Missing DLSS or XeSS files are shown in red on the graphics page, with install instructions.

### Graphics

- Wet ground in rain is no longer too dark.
- Torches at night no longer produce light shafts.

### Setup

- `Install-Extras.cmd` installs FFmpeg, DLSS and XeSS in one go without asking about each one. New Install-Extras scripts for macOS and Linux. Credit for the scripts VolyFnap!

### Stability

- Fixed a crash during loading when the graphics driver was not running.
- If DLSS frame generation freezes the game, it is disabled on the next start.
- A game freeze now writes a dump file to the log folder.

## 1.1.0 (2026-12-08)

### Highlights

- The hero can eat and drink while walking or running, like with the Update Pack.
- Better compatibility with the Update Pack, and much better support for large mod collections.
- A carried torch lights up twice as far, and its flickering flame makes the shadows around you move.
- Menus, pages and conversations now fade in and out smoothly.
- Lots of fixes from your reports: quests, companions, the arena, jumping and combat.

### Stability and performance

- If the game froze or crashed right after turning on frame generation (DLSS or FSR), it now starts with frame generation off next time instead of freezing again. It tries again after a game or driver update.
- The smoke over Vengard no longer tears the picture with FSR.
- Characters' shadows are cheaper to draw, so busy places run a little smoother.
- Improved CPU cache use when updating the world's NPCs, which helps most on processors with a smaller L3 cache.
- When the graphics card hangs, the crash report now shows exactly where it stopped.

### Quests

- The Lurker druid stone, the diary and the other items under the rotten tree roots in the cave behind Ben Sala can now be picked up.
- The doorway into the lowest rooms of the Mora Sul temple is no longer blocked.
- The leap of faith by the waterfall near Domenik's farm now teaches Acrobatics. Falling speed is capped like in the original, so long falls also hurt the same as they did there.
- Companions put on armour you give them straight away, also after loading a save (for example Thorald's Nordmar armour).
- When an NPC starts a fight with you in a conversation, it stays one-on-one: Elber's mercenaries no longer join in.
- Arena: pushing your opponent out of the ring no longer wins the bout - only you leaving it counts, like in the original. Another fighter walking out of the arena no longer completes his quest for you, and an opponent who leaves the ring stops fighting.
- Arena spectators without a seat watch from where they stand, so Wenzel and the lighthouse guard stay at Cape Dun's lighthouse.
- The fleeing orcs and rebels of a beaten Nordmar camp or town now disappear within seconds instead of running around the valleys.

### NPCs and companions

- NPCs stay put for the whole conversation instead of walking off or going back to work mid-sentence (like Thorek at his anvil).
- Ingvar no longer gets stuck inside his smithy wall after sleeping, so you can talk to him again.
- A seated NPC who spots your drawn weapon now stands up properly instead of sliding out of the seat.
- A companion left behind while you swim waits on the shore and catches up once you are back on land, instead of appearing in the sea. Companion swimming will be added in a later update.
- Companions fighting behind you no longer teleport back to their home spot when you run on (for example during the battle for the Hammer clan's mine).
- Trolls waiting behind each other no longer spin on the spot.
- Orcs and other speakers move their heads naturally when they talk, such as an orc raising his chin proudly.
- NPCs turn the spit at the barbecue, and waterpipes move along with their smokers. The hero picks up and puts down the waterpipe's hose too.

### Combat

- Once you have the sword master perk, normal swings stagger weaker enemies instead of knocking them to the ground; power attacks still knock them down. This follows the Update Pack's fix.
- Enemies no longer treat every small stagger as a big one, so they follow up with knock-down power attacks less often.
- After you beat an enemy, the targeting moves to the next one straight away.
- Inside your own Mist spell you are safe from archers and mages outside it.
- Wolves and other animals dodge to the side in quick bursts instead of slowly circling you. Minecrawlers block with their claws raised.
- Sword and shield (or a torch or staff alongside a weapon) are drawn and put away together.
- A bloodfly sting can poison you even when your armour stops the damage, like in the original.
- Drawing a bow or crossbow no longer makes a sword sound.

### Movement and actions

- Jumping looks right again: no more frozen pose in mid-air, and the camera no longer zooms out when you jump or fall.
- Drawing a weapon, eating, drinking or using a quick slot in mid-air now happens when you land, with the proper animation. You can no longer heal instantly mid-jump.
- Using an item while knocked down waits until you are back on your feet.
- Quick slots and potions can't be used while sneaking or blocking, like in the original.
- Picking a lock is quicker, like in the original: a chest opens about 1.5 seconds sooner.
- The hero gestures while talking with a torch in his hand.
- Lecterns and stone tablets can be read straight away.

### Items and loot

- Reloading a save now rerolls the loot in unopened chests and traders' random stock, like in the original. Before, they always came out the same.
- Fire, poison and explosive arrows you make yourself now stack with the ones you buy. Existing saves merge the two stacks when loaded.
- A chest standing just outside a hut's private room can be opened even with villagers around.
- When digging up a treasure, the hero says whether he found something, as the Update Pack does.
- Magic potions are drunk first and then cast, so their effect shows properly.

### Interface

- Switching between the inventory, skills, spells, log and map crossfades smoothly while the page bar stays in place.
- Picking a conversation topic with a number key no longer also uses that quick slot.
- Road signs show the name of the place they point to.
- The name of a seated NPC now appears above them, not where they were standing.

### Graphics

- With ray-traced lighting or path tracing, characters are lit smoothly instead of looking blotchy.
- Moving objects such as flying arrows, tumbling items and debris no longer leave a smeared trail with anti-aliasing or upscaling on.

### Physics

- Dead bodies no longer fall through the ground after a long fall, and animals killed on a slope lie on it instead of sinking into it.

### Update Pack

- The Update Pack's interface art now shows: its loading screen, with the loading pictures inside its frame, and the town icons on the world map.
- The journal looks right with the Update Pack installed. The Update Pack's extra traders and teachers tabs are left out for now.
- The Update Pack's new sounds play.
- With the Update Pack, hits show its blood and spark effects, matched to the weapon and to what is hit.

### Mods

- Large mod collections work much better: mods that repeat objects or NPC IDs no longer lose whole parts of the world or break saving, uncompressed mod textures (such as World Texture Mix) load, and the harbour and monastery materials ported from Gothic 2 display correctly.

### Marvin mode (cheats)

- New watch command: puts the camera on an NPC. New ai command: shows what an NPC is currently doing.
- Typing "marvin" now works however fast you type it.

## 1.0.7 (2026-12-05)

### Fixes

- Hours of play no longer slow the hero down: after a few hours he moved at 15-30 steps a second while the game still drew at full speed, until a restart.
- Quitting no longer frees memory the graphics driver may still use; on some AMD cards Quit could stop the whole system.
- With a second display, the pointer no longer slips over to it in play, on pages or in conversations.
- A mod whose sectors carry unnamed layers (the Consequences mod) no longer stops new games and loads.

### Quests

- An escort following the hero counts as arrived: bringing an NPC to a place or a person no longer needs a "Wait here!" next to them first.
- The quest log shows a running kill quest's kills per target ("Warrior 1/1, Scout 2/3"), so the one still missing can be found.
- Knock-outs by companions and other NPCs count for quests that ask for a defeat.
- When Ardea's people come back after its liberation, the town turns rebel and the hero's reputation there goes to 100%; Gotha does the same once it is rebuilt. Saves made before this are put right on loading.
- After a town is freed, the occupiers that flee are gone once out of sight instead of standing frozen for good (no experience for them, as in Community Patch 1.75).
- Town uprisings: rebels standing ready can no longer be killed by sneaking, a preacher stops his sermon when the fight starts, and a rebel who cannot reach his attack point gives up after a while.

### NPCs

- Traders, workers, sitters and walkers call out to the hero as he comes by, as in the original: Abbas, the water trader by Braga, greets him again.
- Companions remark on the places they are taken to: Cyrus speaks up at Ortega's cave.
- Guards at gates and caves hold a halberd or spear at their post, as in the original.
- An enemy the hero shoots from far away runs at him instead of giving up.
- Porgan's healing shows its light on the hero.

### Combat

- An attack swings to the side of the foe in focus, or else to the side of the movement key held (W with A or D swings forward), first person too, as in the original.
- When one kind of arrow or bolt runs out, the hero takes up the next he has; with none left he says so and goes back to his melee weapon.
- Small creatures (meatbugs, rabbits, snakes, turtles) die at one blow, and companions no longer draw their weapons at every kill of one.
- The hero's arrows no longer hurt companions in his party.
- Putting away a sword and shield no longer turns the sword arm out to the side.
- A picked pocket gives new items and leaves the victim's own things, as in the original.

### Movement

- The hero swims with empty hands: his weapons are put away and a lit torch goes out (it is used up). Quick slots, potions and the weapon key do nothing in the water, and Shift while swimming no longer drains stamina.
- A jump keeps its pose and the camera until it turns into a fall: the view no longer widens and the weapon no longer swings out on every jump.
- A torch put away while taking something, at a chest or a lock, is put away once he is up: the torch stance no longer stays on with no fire in caves.

### Graphics

- Hair, beards and fur are cut out cleanly instead of a blended fringe that glowed in caves and at night.
- Far lights shine the same whichever way the camera looks (Lago from the waterfalls at night), and reach 350 m instead of 250 m.
- Distant clouds melt into the horizon haze with their bases at varied heights; the straight line a few degrees above the horizon is gone.
- Turning DLSS Frame Generation on no longer crashes the game when the graphics driver refuses what it needs; frame generation then stays off and the log says why.

### Magic

- In an animal's body the hero is judged as that animal, as in the original: its own kind leaves him be, its hunters go after him, and people treat him as they treat that beast. As an animal he no longer jumps or sneaks, and he walks, runs and sprints at the animal's own pace.
- Turning back from an animal gives the hero back what he held, not drawn fists.

### Interface

- A double click on a save loads it; on the save page it saves.
- The trade page names the merchant (liberated traders showed "RebTrader_02").
- Lago's prison door shows no name, and object names hang over the object's middle instead of a door's hinge.
- A focus name drawn at the screen's focus slot keeps its colour.

### Cheats

- Enemies finished with Marvin mode's kill or defeat give experience when the hero or his party struck them last, as in the original.
- Creatures made with spawn, and summoned ones, show their name when targeted, give experience, and leave bodies that can be looted and are kept in saves.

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
