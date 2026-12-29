# Changelog

Player-facing changes in each alpha build, newest first. Downloads are on the [releases page](https://github.com/sirusmonkey/Dungeon-Reborn/releases). 0.1.46 is the first public release; earlier versions were private test builds.

## Alpha 0.1.47 - First climb, leaderboards and loot protection

- New games cast your skills automatically, so new players aren't stuck on the first boss. Existing saves keep their setting; change it under More, then Settings, then Combat, then Warrior auto skills.
- The button before a boss now says Challenge Boss.
- After losing to a boss, the result screen tells you when you have gold to spend on skill ranks or gear upgrades.

- Boss forecasts account for automatic skills, cooldowns, recent losses, heavy attacks, enrage, guard, healing and party support. Manual casts can still improve your chances.
- Bosses on your first climb have less health around floors 40–60. The usual curve returns by floor 80.
- Offline combat earns rewards at 10% of normal pace for up to eight hours. Skilling continues at full speed.
- Your first boss tip now links to upgrades and rewards. More also has quick actions to collect rewards and review upgrades.
- Through floor 60, More shows a single dot for waiting rewards. Open it to see the individual counts. Regular kills show gold and XP together.
- More → Leaderboards shows the top 25 by Ascension and best floor. Choose when to share your score or remove your entry. The board requires the latest public version.

- The offline recap now shows automatic sales from a full backpack. View offline sales lists the gear and gold credited for each item.
- Mythic gear is protected from automatic sales by default. Change this under More → Settings → Loot. Upgraded gear is always protected from automatic sales.
- If all spares are protected, the game warns you to free a slot and reports blocked drops in the recap.

- The pause and resume buttons now have larger, centred icons and a wider tap area.

## Alpha 0.1.46 - Better Ascensions

- Offline progress: fights keep going for up to 8 hours while the game is closed, at 10% of your normal pace. Skilling jobs still run offline at full speed.
- Player names: the game asks you to choose a name (3 to 16 letters, numbers or spaces) the first time you enter the dungeon, ready for leaderboards. There's a Random name button, and you can change it any time under More, then Settings, then Profile. Your name shows on the title screen and stays if you start a new game.
- Unlimited Ascensions stay winnable: monster health is 4x, 16x and 64x in Ascensions 1 to 3, then doubles each Ascension after that (128x, 256x, 512x and so on) instead of multiplying by 4 forever.
- Fast start: a new Ascension begins at a quarter of your best floor in the climb you're leaving (floor 371 after reaching 1500), up to floor 501, instead of floor 1.
- Ascensions pay properly. Fight gold and XP are paid at the same level as Ascension gear (your previous best floor plus the floor you're on), plus 50% per Ascension. Before, gold and XP dropped back to early-floor amounts.
- Boss clears and hall gates give Soul Shards again in every Ascension: half the normal amount in Ascension 1, the full amount in Ascension 2, and more after that. Ascension boss clears can also drop Reforging Crests again.
- Ascension perks: every Ascension you start gives 2 perk points. Spend them under More, then Soul Shards on +20% attack, +20% health, +6% attack speed, +25% gold or +25% XP per point. Perks are permanent and reset for free. If you're already in Ascension 1, your 2 points are waiting.
- Titles: Ascension 1 makes you an Ascendant, then Exalted, Transcendent, Eternal and Mythbound. Your title replaces "Hero" next to your class, shows on the title screen, and your hero glows in the Ascension's colour (gold, blue, violet, red, white).
- Each Ascension now multiplies monster and boss health by 4 instead of 2: 4x in Ascension 1, 16x in Ascension 2, 64x in Ascension 3. If you're already in Ascension 1, monsters switch from 2x to 4x straight away.
- Leaderboards and online features (coming later) will only be open to players on the latest version. Older versions keep working offline; Settings, then Updates shows whether you're eligible.
- The game now tells you when a new alpha is out. It checks for updates at most every six hours, shows what's new, and opens the download page if you tap Download. Tap Skip this version to stop being reminded about that one. More, then Settings, then Updates has a Check for updates now button and a switch to turn off update prompts. Only a small version file is downloaded; nothing about you or your save is sent.

## Alpha 0.1.45 - Better Ascension drop rarity

- Each Ascension improves drop rarity. Ascension 1 drops no Common gear and doubles the Mythic chance (about 15% of drops). Ascension 2 drops no Rare gear either, so every drop is Legendary or Mythic (about half Mythic). Each Ascension after that adds more Mythic chance.
- In an Ascension, boss drops use the same improved odds and can come out Mythic instead of Legendary.

## Alpha 0.1.44 - One stat per item, better Ascension loot and a stronger Sell all

- Gear found in an Ascension now starts at the level of your best floor in the previous climb and keeps rising as you go: floor 1 of Ascension 1 after reaching floor 2077 drops level 2078 gear. Crafted and Soul Shard gear follows the same level.
- Boss, event and raid trophies only lock themselves when they're an upgrade. Trophies already in your bag that aren't upgrades are unlocked once.
- Every item now has one stat instead of a main stat plus up to four extras. Each slot has a list to roll from (a weapon can be Attack, Crit, Speed and so on), and about half of drops get the slot's main stat. Rarity makes that one number bigger: Rare is about 2x a Common, Legendary about 4x and Mythic about 8.5x. Trophies keep their signature stat with their named effect added in.
- Gear you already own is converted when the game loads: each item keeps its main stat and its extras are added into it. Overall power stays about the same (within half a percent on the tested phone save), but cooldown reduction and drop chance now only come from items that roll those stats.
- Upgrading raises the item's one stat by 5% per rank.
- Sell all and Salvage all now clear every spare piece that isn't an upgrade, not just pieces that are worse in every stat. Locked, favourite, upgraded, loadout and matching set pieces are still kept.

## Alpha 0.1.43 - Ascension, Settings page and Spend everything

- New: Ascension. After reaching floor 1500, go to More → Soul Shards to restart at floor 1 with every monster and boss on double health. You keep your level, gear, talents, shards, relics, followers and pets, and each Ascension doubles monster health again. Your best floor in every Ascension is saved as a record, and the top bar shows it as "A1 · Best 840".
- Settings now have their own page (More → Settings), grouped into Display, Combat, Loot, Rewards and alerts, Audio and Save data. Several switches were merged: one Combat effects picker (Full, No particles, Minimal), one "Under the fight" picker for the DPS line and combat log, one switch for all notification dots, and one "Ask before" switch with a "Choose which" list. The duplicate Mute button is now a switch next to the volume sliders, and the boss and climbing build pickers moved next to Build loadouts.
- Smoother: changing text size no longer causes a hitch every half second, changing a setting no longer rebuilds the whole page, and the once-a-second reward check is about 6x faster, so the regular stutter on every screen is gone.
- Spend everything (More): one button buys equipped gear upgrades, follower and pet upgrades, skill ranks (cheapest first) and spends Talent Points on a balanced build. It shows the full breakdown and total before you confirm.
- Ascension records on the Soul Shards screen: each Ascension's best floor, how long it took to reach floor 1500, your level at the start and end, and the date it began. The Ascension card also shows how long the current climb has taken, floors per hour and roughly how long until floor 1500.
- The "Best floor" gain in session stats and the away recap now counts the current Ascension climb instead of showing 0.
- Chapel Moth chests caught, missed and gold earned are shown under Progress on the More page, and the moth makes a sound when it arrives.
- New Low power setting (on by default): 30 FPS on menu tabs while you're not touching the screen, 30 FPS when the window isn't focused, and 5 FPS when the game is minimised or in the background. Combat runs at the same speed whatever the frame rate.

## Alpha 0.1.42 - Boss forecast, hold to buy and build swapping

- The boss button shows a forecast before a boss floor: Likely win, Close fight or Not yet. The stuck advisor shows the same forecast.
- Upgrade all followers and pets: one button on Company and Pets that buys gear cheapest first and spends ready Bond points, with the cost shown first.
- Hold an upgrade button to keep buying, faster the longer you hold. It works on skills, follower skills, follower gear, Bond talents and talents, and can be turned off in Settings.
- Every confirmation now has a Don't ask again tick box. Turn them back on under Settings.
- Craft Max makes up to 25 pieces of gear at once.
- A "Since you were away" recap shows levels gained and offers to claim ready rewards or show affordable upgrades.
- Build swap: pick a saved build for boss floors and another for climbing, and the game swaps between them for you.
- Text size goes up to 130% and 150%. New Vibration setting (Off, Light, Strong) for phones.
- New (placeholder): every couple of minutes a Chapel Moth flies over the fight carrying a chest and hovers there for 30 seconds. Tap the chest or the moth to grab it for gold worth about 30 kills; ignore it and the moth flies away with it. It only appears while you're watching the Dungeon screen.
- Fixed fast taps on the fight being ignored. Taps during the Tap Strike cooldown or between enemies are now held (up to 4) and strike as soon as they can.

## Alpha 0.1.41 - One-tap builds, undo and smart retries

- Auto-spend on the Talent Tree spends all your Talent Points in one tap for Boss damage, Survival, Gold and XP or a Balanced build.
- Upgrade all on the Gear screen upgrades equipped items cheapest first, with the count and total cost shown before it spends.
- Undo a talent or Soul Shard purchase within 10 seconds for a full refund.
- New Power score in Run bonuses, with a banner showing the change after each purchase.
- Smart boss retry (Settings): tries a boss again once your Power has grown 10%, 25% or 50% since the loss, even with Auto-challenge off.
- Optional auto-claim of ready rewards (Settings, off by default).
- Nearly done in More lists the achievements, contracts and gear sets closest to completion.
- The skilling Job queue shows when all queued work finishes, and Repeat last job restarts your previous job.

## Alpha 0.1.40 - Search, Max buys and talent plans

- Search from the top of More for any menu, upgrade, setting or guide article, and jump straight to it.
- Max buttons buy every affordable rank at once for Soul blessings, Soul Paragon and hero talents, showing the number of ranks and total cost first.
- Talent plan: queue talents in order and new Talent Points from level-ups are spent on them automatically. Spend points on plan uses points you already have.
- Stuck on a boss? After two losses in a row on the same floor, More estimates how much more damage or health you need and lists upgrades you can afford right now. The boss loss report points to it.
- Daily and weekly checklist in More and Rewards: login, play-time rewards, daily contracts, each weekly contract, and raid and event first clears, with reset timers. Tap a row to open it.
- Last 24 hours in More charts best floor, level and gold per hour.
- Filter the backpack by stat (Attack, Health, Speed, Crit, Gold, XP, Drops, Cooldown or Mana), highest value first.

## Alpha 0.1.39 - Clear upgrade requirements and tracking

- Bigger backpack: buy up to 8 upgrades of 4 slots each in Gear crafting, growing it from 28 to 60 slots. The first costs 1m gold and each one after costs eight times more.
- Track up to 12 upgrades from any requirements card or the new Recommended upgrades list. Tracked upgrades show what's missing in More, and a banner and More badge tell you when one becomes affordable.
- Recommended upgrades in More lists what you can afford right now, then what you're closest to, with a button that jumps to each one.
- Tap the gold or Soul Shard counter for a currency breakdown, including where this session's gold came from. A This session card in More sums up gold, XP, levels, floors, kills, loot, shards and materials.
- Rename your three build loadouts. More shows your five most recent menus.
- Choose which actions ask "Are you sure?" in Settings, including new optional prompts for Soul blessing and Paragon purchases and talent refunds. Claimed achievements and discovered collection gear can be hidden.

- Upgrades now explain what you're missing. A requirements card lists each requirement with a green or red dot and your progress (gold, materials, Bond level, Soul Shards, Reforging Crests, Talent Points, earlier talents, best floor, backpack space), then a line such as "Missing: 7 materials and 6 Bond levels." and where to get each missing resource.
- Cards cover gear upgrades (with the stat gains for the next rank), crafting, Mythic commissions, follower and pet kit ranks, reforging, talent paths, evolution, pet adoption, the hero talent tree, Soul blessings and Soul Paragon. The Paragon card lists which blessings still need mastering.
- Class skill, follower skill and bounty exchange buttons say what's missing when they're disabled. Class skills preview their effect after the ranks you're buying.
- Locked skilling recipes can be tapped to open their requirements, with buttons that jump to the skill where each missing ingredient comes from.
- Fixes: the Elite and Event exchange buttons now match the rules (floor 50 for Elite Marks, floor 100 for Event Sigils, and a free backpack slot for gear). The Raid Seal exchange checks the raid's floor. Exchanges no longer spend currency when the backpack is full.

## Alpha 0.1.38 - Personalised idle automation

- Configure automatic Warrior skills and their casting priorities, with a selectable Mend health threshold. Each follower skill and the active Moth/Raven cast can be individually enabled or disabled. Existing basic attacks, passive pets and cooldowns continue normally.
- Queue normal gear crafts and upgrades. Jobs wait for funds, materials, backpack space and safe combat; queued equipment is protected. Undo your most recent manual sale or Sell Junk batch when you have its exact proceeds and sufficient backpack space.
- Choose preferred relics in priority order and enable automatic selection, with the first offered relic as fallback.
- Compare saved builds side by side, including projected attack, health, speed, crit and equipped pieces.
- Search the bestiary by known enemy, region or type. View real regional drop rules, rarity weights and regional boss trophy information. Gear collection shows progress by region.
- Choose an offline farming focus for balanced, gold, hero XP or loot rewards. Hero and skilling milestone estimates and an active pet Bond progress and ETA tracker update automatically.
- Filter the combat log, favourite in-game guide articles, enable rarity letters and adjust text size from 90% to 115%.
- Updated game guide and save-compatible settings. All new unattended spending and Warrior/relic automation default off.

## Alpha 0.1.37 - Smarter idle progression

- Follower and pet kit upgrades support 1x, 10x and Max with exact affordable costs. Hold the Warrior gear Upgrade button to repeat while affordable.
- Optional auto-salvage removes new dominated low-rarity drops while protecting favourite, equipped, saved build, locked, upgraded and Mythic gear. Active-build gear comparisons show actual attack, HP, attack rate and critical stats.
- Recipe material trackers show missing ingredients and their gathering, recipe or market sources. Skill Bag supports search, categories and resource sources.
- Save remaining skilling jobs into three reusable queue presets. Favourite recipes and town markets are quick to reach. Per-market optional automatic consumable restocking respects daily supply and gold; each town offers one local reward potion per day.
- Food and potions now provide bonus gold, combat XP, loot chance or skilling XP. Existing stock is retained. Reward buffs are capped, do not stack and never heal or increase combat power. Existing healing skills remain available.
- Collect all login, time, quest and achievement rewards in one action, and view the daily/weekly activity checklist. Campaign boss attempts and per-floor personal best clear times are saved.
- Choose combat speed from 1x to 2x, floating damage numbers, battle DPS/log visibility and optional 30 FPS battery saver. Game guide updated for all changes.

## Alpha 0.1.36 - Quality of life

- Save and equip three gear and hero talent loadouts. Saved build items and favourites are protected from sale and salvage.
- Review the last campaign boss loss with damage, survival, remaining health and retry advice. See damage for the Warrior, each follower and the active pet separately.
- Queue up to ten finite gathering or crafting jobs; queued batches continue offline. Pin favourite activities for quick access.
- Configure auto-equip minimum rarity and gain threshold, filter loot alerts, search equipment and show favourites only.
- Automatically use owned healing potions under a chosen HP threshold or offensive/defensive potions on bosses.
- Follower and pet kit comparisons show effective next-rank bonuses. Raids and events record recent outcomes and rewards.
- Daily and weekly reset countdowns and an expandable offline earnings breakdown.
- Settings include reduced battle motion, optional combat particles and configurable navigation notifications. Export or restore a save through the clipboard with local pre-import backup and confirmation.
- Updated searchable game guide and compatible existing saves.

## Alpha 0.1.35 - Pet scale, talent effects and new app icon

- Smaller battlefield pets still animate alongside the Warrior, at 60 pixels instead of 76 pixels.
- Pet and follower talent screens show three useful paths with current effects, meaningful previews and capped ranks. Previously learned ranks remain invested and can be refunded freely. Gear cards indicate when their current build already caps an effect. Utility pet Finesse blocks additional XP-only investment at maximum Bond level.
- Small pet Bond and gathering XP bonuses accumulate fractional XP instead of being lost to rounding. Follower damage talents affect damaging skills as well as basic attacks; offline estimates include follower attacks and the Raven's lightning. Successful raids and event dungeons award pet Bond XP.
- Pet abilities display their actual gold, loot, skilling, heal, strike or ward effects, including live recharge and healing threshold where applicable.
- Saved climb, follower and pet progression carry forward when updating the installed app.
- The searchable game guide explains the latest follower and pet talent effects, audio settings and profile portraits.
- New original app icon for the Android launcher and a 512×512 store-ready artwork, with dedicated adaptive foreground and background.

## Alpha 0.1.34 - Portraits, followers and animated pets

- Choose from thirteen existing character and evolved follower portraits in Hero or from the Gear showcase. The selected portrait is cosmetic, saved and used in the header, Hero and Gear screen.
- Mage, Thief and Archer are now consistently called Followers in the UI and guide. Their redundant talent cards are grouped into three focused paths, showing spent ranks, effective bonuses, remaining Bond points and capped benefits. Existing learned ranks and skills remain.
- Active pets fight visibly between the hero and enemy, with new flying, running and action poses for each of the six pets and their three evolution forms. Heal, strike, guard, gold and loot effects match the active pet's existing ability.
- Includes the complete soundtrack and independent audio controls from Alpha 0.1.33.

## Alpha 0.1.33 - Underground symphony

- Six original looping fantasy music tracks now cover the title screen, underground, surface, sky, bosses and town/skilling hubs.
- Music crossfades smoothly and resumes your previous position when returning to an area. Elites add adaptive regional percussion, and the boss track gains intensity below 25% boss health. Raid phases keep their shared boss soundtrack.
- Twenty-five new sound effects cover class attacks and abilities, enemy combat, critical strikes, loot rarity, upgrades, gold, level-ups, UI and victory or defeat.
- More → Settings now has independent Music, Combat effects and UI effects volume sliders. Master mute still works, and preferences save automatically.

## Alpha 0.1.32 - Game guide, Raids tab and tidier menus

- Boss walls past floor 1000: every new region of 125 floors makes bosses 7.5% tougher on top of the normal climb, and it compounds. The first boss of each new region is now a real gear check instead of a free walk. Raids and event dungeons scale from your highest floor, so they get the same step.
- You can now enter raids and event dungeons while skilling or stopped in a town. Entering stops the job (paying what you've earned so far) or leaves town, and a note at the top of the page tells you first. If something else blocks entry, like a run already in progress or a relic waiting to be picked, the note says what it is instead of the buttons just turning grey.
- On PC, widening or maximising the window keeps the game in a centred phone-width column with darkened dungeon art down the sides, instead of stretching everything across the screen.
- Soul Paragon: once every Soul Shard blessing is mastered and you pass floor 1000, spare shards go into an endless rank track in More → Soul Shards. Each rank gives +1% attack and +1% health. Rank 1 costs 50 shards and each rank after costs 10 more.

- Raid more: once a raid's weekly reward is claimed you can replay it as often as you like. Replays pay half the gold, XP and materials plus some Raid Seals, but no Soul Shards, Crests or trophy.
- Raid power levels: every raid and difficulty now has 1x to 5x buttons above Enter. Power multiplies boss health and damage, and each level unlocks when you clear the one before it. Rewards scale with power (1x, 1.5x, 2x, 2.5x, up to 3x at 5x), for the weekly reward and for replays.
- Each raid card shows your highest cleared power and best time. If you had already cleared a raid, its 2x is unlocked straight away.
- Event dungeons work the same way. After a difficulty's weekly reward is claimed, Expedition, Veteran and Mythic can be replayed for gold, XP, materials and Event Sigils. Each has its own 1x to 5x Power row, with the same unlocks and reward scaling. Power progress belongs to the difficulty, so it carries over when the weekly dungeon rotates.

- Raids now has its own button on the bottom bar, just before More. It opens on a "This week" summary (raid and event rewards left, plus your Seals, Sigils and Marks) with two big picture cards below: Endgame raids and Elite & event dungeons. Each page has a back button to the summary. Its badge counts the raids and event runs you can still enter this week. More's badge now only counts quests, achievements and rewards.
- Pets moved from More into Party, as a fifth tab next to Companions. Tap any pet card to open it (the separate View familiar buttons are gone), and your active pet's card is highlighted.
- The More menu is shorter: Gear crafting sits with the Game guide, Bestiary and Gear collection, the Progress card no longer shows Soul Shards twice, and the old How to play card is gone now that the Game guide covers it.

- New in-game Game guide (More → Game guide, replacing the old Hall guide). 78 articles in 12 topics cover everything: getting started, combat and bosses, hero and talents, every class skill, gear and loot, companions and pets, skilling and towns, rewards and Soul Shards, elites, events and raids, regions and relics, tips and a glossary.
- Search the whole guide by typing a word like raid, salvage or potion. Matching titles come first, and every result names its topic.
- The guide reads its numbers (boss timer, backpack size, offline cap, skill cooldowns, relics, pets and set bonuses) straight from the game, so it stays correct as the game changes. The twelve halls and the Abyss with their bosses and foes are still there under Regions, bosses and relics.

## Alpha 0.1.31 - Quality-of-life polish

- Combat statistics on the More screen now include a session summary: time in combat, average and best DPS, biggest hit, kills per minute, seconds per kill, floors per hour, and boss count with last and fastest boss time. A Reset session stats button starts a fresh count.
- Gear comparison: bag icons show the exact loadout-rating change (for example ▲ +3.2), the Backpack header counts how many shown items are upgrades, and selected items compare item power side by side. Tapping a worn slot names your best spare for that slot and its rating change.
- The Backpack remembers its sort and rarity filter between sessions, and there's a new Item level sort.
- The More tab and its Quests, Rewards, Achievements and Elite, Events & Raids links show the number of rewards and raids ready, not just a dot.
- Reward chests count the gold up as they open. Legendary and Mythic drops flash the battlefield and spin as they land, upgrades pop a green "▲ UPGRADE" tag, and the loot banner pulses for big finds.
- Combat skill buttons glow green with a thicker frame when ready, and the countdown turns green in the last second. Skill cards show "Recharging 3.2s of 8.0s · 60%" while charging and a green "● READY" when ready.
- 17 new endgame achievements: floors 3500, 4000 and 5000; hero levels 250 and 750; 100,000 and 250,000 kills; 100, 200 and 300 bosses conquered; wearing 1, 4 or 8 Mythic items; +10 gear in all eight slots; 100 crafts; and 500 salvages.

## Alpha 0.1.30 - Endgame raids

- Three permanent endgame raids open at floors 1000, 1250 and 1500. Each has Normal and Heroic difficulty, three sequential 30-second boss phases, evolving boss artwork and unique mechanics.
- Earn Raid Seals, Soul Shards, Reforging Crests and guaranteed exclusive Mythic trophies. Collect all three trophies to unlock Legacy of the Triumvirate.
- Raid clears reset weekly and lifetime fastest combat times stay recorded. Abandon, timeout and defeat return you to your saved campaign fight. Four new raid achievements.
- Added sixteen original raid artworks, distinct attack animations and combat effects. Access via More → Elite, Events & Raids → Endgame raids.

## Alpha 0.1.29 - Elite encounters and exclusive event dungeons

- Regional elite champions appear from floor 50, with unique sprites, mechanics, scaling rewards and Elite Marks.
- Four weekly event dungeons offer Expedition, Veteran and Mythic difficulty, exclusive bosses, unique environments and boss attack poses. Unlock tiers at floors 100, 500 and 1000.
- Each weekly clear grants Event Sigils, materials, Soul Shards and a unique Mythic trophy. Exchange Marks for gear and reforging crests, or Sigils for event trophies.
- Resume an event from its saved checkpoint, or return safely to your campaign. Six new encounter achievements track progress.

## Alpha 0.1.28 - Evolved combat and reforging

- All evolved companions now have unique battle outfits, idle poses and three-stage attacks. Each pet form has an active ability pose, and familiars are visible in the skilling job card.
- Bosses can award Reforging Crests. At kit +5 and Bond level 15, each slot can be commissioned using a crest or eight Soul Shards plus materials. Choose Power, Finesse, Bond or Standard and switch unlocked focuses freely.
- Six new Party achievements reward adoption, evolution, reforging and kit mastery. The Party achievement filter shows these milestones.
- Existing saves receive up to five catch-up crests according to best floor. The former kit bonuses are retained for Standard and uncommissioned gear.

## Alpha 0.1.27 - Companion and pet progression

- Three companions can develop individual equipment kits, nine-node talent paths and three evolutions. Existing training ranks are preserved.
- Adopt and raise six pets with distinct combat, loot or skilling specialties. Pets earn bond XP online and offline, have their own kit and talents, and evolve twice. An active pet appears beside the party.
- Advanced adoption and evolution use Soul Shards, creating up to 1,331 shards of additional purchases.
- Added 39 new pixel-art pet forms, companion portraits and equipment/talent icons. Includes the prior late-game curve, Collect All, shop and Salvage Junk fixes.

## Shipped in 0.1.27 - Salvage Junk, Collect all and a working Soul Shard shop

- Late floors are tougher. After floor 50, enemy health and damage now rise more steeply, and late bosses no longer get a health discount. Floor 100 is about 1.2x tougher and floor 1500 about 2.8x. Floors 1-50 are unchanged, and your best floor never drops. Strong heroes now reach a boss they need levels, gear or active skills to beat instead of climbing forever.
- Fixed the Soul Shard shop. After buying a blessing the page now updates straight away, so you can keep ranking up. Before, it kept showing the old price and silently ignored further taps.
- Quests (Story, Daily, Weekly) and Achievements have a Collect all button that claims every ready reward at once.
- Achievements now work like Quests: ready rewards first, then unfinished ones by category, with claimed achievements in a closable Completed menu.
- Gear has a Salvage Junk button next to Sell Junk. It breaks down the same spare pieces for materials instead of gold, and counts toward salvage quests.
- When an item can't be sold, the Sell and Salvage buttons now say Locked or Worn instead of just greying out.

## Alpha 0.1.26 - Automatic hero growth, gear balance and cleaner Quests

- Level-ups now improve your stats automatically. There are no attribute points to assign, and any unspent points from older saves are applied without changing your previous choices. Talent points are still spent in the Talent Tree.
- Gear now has diminishing returns on stacked bonuses, upgrade and enhancement costs scale with your floor, and comparisons use your whole loadout. Auto-equip and Sell Junk only act on clear upgrades and never touch locked or enhanced items.
- Quests now has separate Story, Daily, Weekly, and Goals sections. Daily rewards ready to claim appear first, and the Rewards shortcut opens Daily directly.
- Claimed quests move into a closable "Completed" menu in each section, so Quests stays short. It remembers whether you left it open.
- Hero makes combat stats and the log easier to read. Town markets separate supplies from commissions and tell you why a commission is unavailable.

## Alpha 0.1.25 - Regional story artwork

- Added unique art for all 12 boss trophy items, regional quest NPCs and town merchants, and all 12 collectible chapter seals.
- Added four illustrated event banners and four story achievement medals.
- Regional story has a selectable seal gallery and illustrated portrait cards. Boss trophies display their actual item art in Gear, loot and collection regardless of class. Weekly events, merchants and story achievements display dedicated artwork.

## Alpha 0.1.24 - Regional stories, alchemy and weekly events

- Twelve regional story chapters link the town merchants to the dungeon. Each includes three sequential objectives and a collectible chapter seal, for 36 quests and four new story achievements.
- Added 12 exclusive Mythic boss trophies with named affixes; regional seal rewards provide a one-time catch-up for trophies previously missed.
- Added Herbalism and Alchemy, 12 new herbs, 12 potion recipes and distinct pixel-art icons with two-frame activity animations.
- Potions restore health or grant temporary Might, Haste or Warding during combat. Four weekly event types rotate each Monday alongside three weekly contracts.

## Alpha 0.1.23 - Talents, professions and town merchants

- All 72 talents gain a secondary specialization including companion attacks, boss damage, recovery, profession XP and trade discounts. Existing talent points and ranks carry forward.
- Six new bars, six metal fitting recipes, thirteen smoked ration recipes, twelve regional timber recipes, and twelve advanced tool upgrades.
- All twelve towns have named merchants with their own daily commission, supplies or resource exchange.

## Alpha 0.1.22 - Advanced Warrior and boss balance

- Reworked the way large attack bonuses compound while keeping earned ranks, attributes and equipment rolls.
- Tuned boss health and damage for the twelve regions and the Abyss. Later boss wards reduce exceptionally large hits, resist slows and let heavy attacks partially pierce guard.
- Companions have stronger basic attacks and specials, scale with their own offensive training, and provide stronger bounded support. The Companions page shows basic attack strength and rate.
- Validated representative campaign encounters and an isolated copy of the advanced Warrior save. All 48 campaign samples and 12 advanced-save encounters cleared.

## Alpha 0.1.21 - Skilling artwork and action animations

- Every log, ore, fish, cooked food and bar has a distinct pixel-art inventory icon. Twelve unique tool icons show the current upgrade tier.
- Skilling and the Dungeon job watcher share illustrated progress-driven chopping, mining, fishing, smelting, cooking and forge animations.
- Skill Bag, town market, recipe and completion rows display their actual item artwork. Added matching Dungeon, Party, Skilling, Towns, companion and crafting icons.

## Alpha 0.1.20 (Android debug code 20) - 2026-12-21

The climb no longer resets. Skilling takes over the Dungeon arena while you work, towns let you step away from a fight and return to it, and Mage, Thief, and Archer have their own training pages. Read the update in **More → What's New**.

### Equipment balance

- Early rolls keep their full value. Stacking crit, cooldown reduction, drop chance, speed, or gold gives smaller gains at high totals. Your items, rolled stats, upgrade ranks, and collection progress are unchanged.
- Gear compares the effect on your whole loadout. Auto-equip prefers combat stats on weapons and armor, gives loot bonuses more weight on jewelry, and won't replace locked gear. Sell Junk keeps stat trade-offs and enhanced or locked pieces.
- New enhancement ranks raise the main roll by 5% and secondary rolls by 3% each. Prices scale with the item's floor, rarity, and rank. The price shown is the price you pay.

### Soul Shards and Mythic commissions

- The first boss pays 4 Soul Shards, enough for a permanent blessing. Bossbane boosts your damage against bosses, Bossward reduces damage from boss hits, and Forge Mastery lowers the material cost of regular crafting.
- At floor 126, spend shards at the gear forge for a guaranteed Mythic in a slot you choose. It comes from your deepest hall, with no gold or materials required.
- Tap the shard balance to see what the next boss and gate pay. Boss results show the shards you actually earned. Existing shards and bought upgrades stay intact; old clears don't pay again.

### Hero training and hall gear

- Deep passive training still helps, but Attack, Health, and Gold gain less per rank after rank 30. Hero strikes scale more gently at high ranks, Mend tops out at 75% health, and stacking XP gear no longer speeds up leveling at the same rate. Your level, bought ranks, and best floor stay intact.
- Every hall now has gear for all eight slots. Boss loot comes from its own hall, and crafting gives rare or better gear for the slot you choose from your deepest hall. Missed pieces of earlier collections can still turn up in regular loot.
- Gear comparison shows the stats you'd gain and lose. The start screen keeps both lines of your save summary above **Continue climb**.

### Gear screen lag fixed

- Fixed hitching when opening Gear, upgrading, selling, or using Sell Junk. The inventory reuses item icons, and combat loot no longer refreshes the Gear screen while it's hidden.

### Party passives and follower skills

- Train one shared set of six passives in Party → Skills. Existing Warrior and companion passive ranks carry over; you don't need to buy them again.
- Mage, Thief, and Archer keep their combat ranks and unlock at floors 50, 100, and 150. Their attacks chip in, and they can give the Warrior a small heal, haste, guard, or slow. Companion effects don't stack with the Warrior's stronger buffs.
- Followers now hit for about half as much and heal for at most 6% of max HP. They take turns casting, with a five-second gap for the whole party. Their cooldowns carry over to the next floor, so starting a new fight no longer gives three free casts. Basic follower attacks animate without filling the screen with damage numbers.

### Dungeon pacing and release history

- Auto-challenge bosses is optional in More → Settings. It attempts the next boss after a full farm loop. After a loss or timeout, it keeps farming until you retry manually. Manual challenge is still available.
- The game no longer grants all three companions to a new save just because the Warrior reaches level 100. Previously recruited companions stay in the party.
- What's New now includes past releases and individual update passes. Updated notes show as unread even when the APK version code stays the same.

### Skilling stage and town return

- The Dungeon arena shows the current job instead of the fight while skilling. Fishing has a cast and catch, chopping and mining have tool strikes, and cooking and smelting use a hearth. Watch job opens the scene; Manage skilling job goes back to the controls.
- Stop here in an unlocked town to save the dungeon checkpoint. Return to dungeon restores the same floor, wave, and boss timer. Browsing markets still leaves combat running.
- Stopping in town keeps offline combat off. Active jobs can run offline and finishing one leaves you in town until you return.
- Completed and canceled jobs show what you earned and whether you’re back in the dungeon or still in town. The latest result stays in Skilling after the Dungeon notice clears.

### Party navigation and companion training

- The bottom bar is Dungeon, Party, Skilling, Towns, and More. Party groups Hero, Gear, Warrior Skills, and Companions. More groups goals, the dungeon journal, and extras.
- Mage, Thief, and Archer each have a training page. Preview their abilities before they join, then see the cost and effect of each rank purchase. Previously bought ranks carry over.
- Follower haste and guard ranks extend their duration. Healing ranks reduce cooldown even when the heal amount stops growing.

### Twelve town markets

- The Towns tab shows the campaign route. A new market opens every 125 floors, from Lantern Gate at floor 1 to Starhaven at floor 1376.
- Spend gold on local supplies: copper and tin for Bronze Bars at Lantern Gate, iron and trout at Prism Crossing, or extra coal at Cinderwatch. Purchases go to the Skill Bag. Stock refills at local midnight.
- The town name sits above the Dungeon arena, with a Visit market button. The route and market pages distinguish the town where you stopped from the latest one you unlocked. Earlier markets stay open, and shopping does not move your floor or interrupt a skilling job.

### Dedicated Dungeon and Skilling screens

- The hall, combat skills, and live log sit on Dungeon. Menus use the full screen. Quests and Rewards are under More.
- The Skilling job page shows an animated tool, batch progress, XP, and timers. Gather 1, 10, or 100 items, or keep going.
- Starting a job freezes dungeon combat, including the boss timer. Finish or cancel the job to resume the same fight. Offline time goes to the job if one was active.

### Forward-only progression and timed skilling

- Skilling now opens as a skill list. Pick Woodcutting, Mining, Fishing, Smelting, Cooking, or Forge, then start one timed action
- Cancel keeps finished items. Smelting, cooking, and forge take 1, 10, All, or Keep going
- Starter tools are free. Copper, iron, and steel tools shorten gather time. Fishing still needs no bait
- Cave shrimp cooks without coal. Later fish need coal. Cooked food heals
- Rebirth is gone. The climb never resets. First boss clears and hall gates pay Soul Shards. Permanent shard upgrades stay
- An old save keeps its shards and ranks. Bosses and halls already cleared are marked paid, so loading does not dump a pile of shards

## Hall skilling - 2026-12-21

- More now opens Skilling. Woodcutting, Mining, Fishing, and Smithing tick while the hall fight keeps going
- Halls you have reached open new timber, ore, and fish. Skill levels save with the climb and stay after rebirth
- Smelt bars, forge materials for the existing craft loop, and sell fish for gold
- Offline gather uses the same 8 hour cap as combat

## Helper sprite restore - 2026-12-21

- Mage, Thief, and Archer frames were cut too tight. Staff orbs, bows, arrows, daggers, and slash trails are back from the full animation rows
- Warrior frames were already complete and stayed as they were
- Hall figures no longer clip the wider attack poses

## Gear tab hitch - 2026-12-21

- Gear now keeps bag icons between refreshes and skips the hidden Gear tab during combat loot
- Upgrade, sell, and Sell Junk no longer rebuild the whole bag more than once
- Isolated gear check: open 29 ms, upgrade 83 ms, sell junk 47 ms

## Companion attacks and staggered joins - 2026-12-21

- Mage, Thief, and Archer now swing and cast on the hall
- Mage joins at floor 50, Thief at floor 100, Archer at floor 150
- The Warrior still leads the climb

## Hall party - 2026-12-21

- The Warrior stays the main character and the only climb
- Mage, Thief, and Archer join the hall at level 100 and fight beside him
- Helpers cast their own skills. Company on More levels those skills with gold
- Class switching is gone. The five Warrior orbs stay on the fight

## Boss auto-start - 2026-12-21

- Boss fights start on their own when the boss floor begins
- Challenge Boss is gone. Farm floors still use Challenge Next Floor
- Win, loss, and timeout splash on screen, then clear

## Boss timer - 2026-12-21

- Boss fights now last 30 seconds
- The hall shows the clock on the boss bar
- Pause freezes the clock
- The last 10 seconds enrage the boss if it has not already enraged
- A timeout falls back to the farm floor, same as a boss loss

## Intro screen - 2026-12-21

- The intro hall and hero draw at native pixel size, centered and cropped
- The intro frame is a thin border

## Hero size - 2026-12-21

- Drew the fight hero at native sprite size so the pixels stay tighter

## Fight height - 2026-12-21

- Hero keeps the tall fight view
- Gear, Skills, Quests, Rewards, More, and the pages under More now share the More fight height

## Stage image - 2026-12-21

- The hall painting now runs lower under the fight
- Skill buttons sit on that extra image, under the stage

## Mend ranks - 2026-12-21

- Mend and the other class heals still restore full health after the heal hits 100%
- Extra ranks past that point now keep shortening the wait, including past rank 100
- The old 10 second floor had frozen every heal from about rank 50 onward

## Skill row - 2026-12-21

- Moved the five combat skills out of the hall into a row under the fight
- Skill buttons are smaller squares to match the square skill icons

## Coin splash - 2026-12-21

- Kills now throw small gold coins out of the monster
- Coins land on the hall floor and slowly fade
- Later kills add more coins while older coins keep decaying

## Running build - Alpha 0.1.19 - 2026-12-21

Desktop debug game and phone now run 0.1.19. Last phone build was 0.1.15.

Since 0.1.15:

- 0.1.16 combat feel: class skill icons, hit flashes, crit shake, death particles, loot drops, gold and XP counters, boss health bars
- 0.1.17 attack poses for the old enemies, plus unique boss attacks
- 0.1.18 twelve campaign halls from floors 1-1500, Hollow Abyss after 1500, new enemies, bosses, and a later-floor curve
- 0.1.19 class mastery so Warrior, Mage, Thief, and Archer scale differently

## Alpha 0.1.19 - Class mastery and balance

- Reworked the four classes around distinct scaling attributes, level mastery, critical damage and role-specific attack, guard, slow and haste effects.
- Added diminishing returns for late-game stats and skill damage, a revised high-rank skill cost curve, and accurate skill descriptions.
- Validated representative class builds against early, underground, surface and final sky bosses.

## Alpha 0.1.18 - Twelve-region world expansion

- Activated all twelve roadmap regions from floors 1–1500, with the Hollow Abyss preserved after the campaign.
- Added 36 regular enemies and nine bosses, completing a roster of 52 regular enemies and 13 bosses including the bonus hall.
- Added nine original region sprite sheets, 108 atlas resources, regional combat effects, and nine achievement milestones.
- Updated the wiki, Bestiary, region goals and encounter rendering. Reworked the post-floor-50 health, damage and gold growth for the expanded climb.

## Alpha 0.1.17 - Regional enemy and boss animation

- Added illustrated attack poses for all twelve remaining enemies, bringing coverage to sixteen across four regions.
- Added four distinct boss pose sheets with windup, normal strike, special attack and recovery frames.
- Added regional boss attack art and animated effects, with dedicated healing, enrage, projectile and slam feedback tied to the current boss mechanics.
- Extended the Stage 10 check and desktop preview across the full live enemy roster.

## Alpha 0.1.16 - Combat satisfaction and premium UI

- Added illustrated skill atlases for Warrior, Mage, Thief, and Archer, eight unique icons per class, plus dedicated cooldown labels and ready animations.
- Added eight combat effect sprites, animated critical impact and camera shake, enemy hit flashes, enemy death particles, class-specific attack motion, and enemy archetype-specific attack windups and movement.
- Added matching attack poses for the four Catacomb enemies; the remaining enemies use archetype-based animation with existing sprites.
- Added physical equipment drop animation with rarity colors, synchronized gold and XP counters, and a dedicated boss health bar and entrance title.
- Finished the hero profile, rarity highlights, item comparisons, achievement categories and filters, talent sigils, new navigation icons, illustrated loading screen and animated chest reward reveals.
- Preserved the current 13 daily quests, 34 achievements, expanded equipment and talent content, and Pets page.

## Alpha 0.1.15 - 2026-12-20

- Phone and share build for the larger quest board and the longer reward track
- Daily board grew from 5 contracts to 13
- Time chests now also open at 2 hours and 4 hours
- Rewards shows ready daily contracts and a jump to Quests

## More quests - 2026-12-20

- Daily board grew from 5 contracts to 13
- Added boss, combat gold, crit, upgrade, salvage, craft, 80-kill, and 8-floor dailies
- Quests also shows hall gate, collection, and ready achievement goals
- Desktop only until a new phone build is asked for

## Alpha 0.1.14 - 2026-12-20

- Phone build for the talent-tree rework
- Replaced the 71 placeholder talents with 72 named dungeon talents across Might, Tempo, Damage, Casting, Precision, and Fortune
- Old talent ids refund spent points on first load, then clear
- Resume notes for the next agent are in `HANDOFF.md`

## Alpha 0.1.13 - 2026-12-20

- Phone and share build for hall gear, extra sets, the longer achievement ladder, and the locked Pets page.

## Hall gear, sets, achievements, and pet prep - 2026-12-20

- Added Catacomb, Mire, Ember, and Abyss gear that starts dropping at each hall
- Added Catacomb Guard, Mirewalker, Emberforged, and Hollow Pact sets
- Expanded the achievement ladder for hall gates, extra sets, crafting, and salvage
- Added a locked Pets page and save fields for the later companion slot

## Alpha 0.1.12 - Premium UI overhaul

- Reworked the shared visual style with layered charcoal-blue surfaces, restrained gold accents, clearer borders and distinctive primary, secondary and disabled buttons.
- Refined the HUD, hero stat cards, class introduction, loading layout, ability presentation and the combat camera during tab transitions.
- Added an equipment character showcase and accurate disabled action states, including unaffordable upgrades.
- Redesigned quest, achievement and timed-reward cards with integrated progress and claims. Daily quests appear first.
- Added category-specific achievement icons, bestiary enemy portraits, equipment collection icons and an icon-based crafting list.
- Grouped the More destinations into a two-column menu and separated settings. Restyled the talent connectors and region guide.
- Rendered and inspected every primary and secondary screen in portrait mode; Stage 10, equipment and skill-tree regression tests passed.

## Alpha 0.1.11 Stage 0-10 polish - 2026-12-20

- Added a dedicated startup/loading sequence and tightened the role intro presentation.
- Expanded daily quests from 3 to 5 and achievements from 7 to 25.
- Added achievement categories, progress counts, ready totals, and clearer shard reward banners.
- Improved crafting affordability states and daily-contract visibility.
- Prevented fast combat damage numbers from piling into unreadable blocks.
- Cleaned the offline-haul summary and top-bar title treatment.
- Added the `--stage10-content` regression pass and updated stale hall-band QA expectations.
- Removed the accidental 85,185,730-byte `NUL` duplicate of the old 0.1.7 APK. The matching download remains available in Downloads.
- Exported and verified the signed Android debug APK as version 0.1.11 (version code 11).
- Completed the regression matrix and recorded results in `QA_REPORT.md`.

## Stage 10 additional content - 2026-12-20

- Daily quests on Quests, claimed for gold
- Bestiary, gear collection, achievements, and crafting from More
- Gear upgrade with gold, up to +10
- Salvage spare bag gear for materials
- Alpha 0.1.10

## Equipment replacement — 2026-12-20

- Replaced seven-slot flat gear with Weapon, Off-Hand, Helmet, Chest, Gloves, Boots, Ring, and Amulet
- Gear now uses multiplier stats and four rarities
- Added Valor and Fortune sets that stay complete after selling
- Old saves convert into the new slots
- Rebirth now keeps gear

## Skill tree — 2026-12-20

- Added a 6-branch skill tree on the Skills tab
- Skill points come from a starter pool and hero levels
- Tree bonuses raise combat and economy stats
- Reset Tree refunds spent points

## Audio mute and theme — 2026-12-20

- Added looping background theme music
- Added a Mute button that silences music and sound effects
- Mute stays saved between launches

## Stages 4 through 9 — 2026-12-20

- Added Gloves, Ring, and Amulet, and inventory sorting
- Added Grave Brute and unique boss behaviours
- Added Pause, boss victory gold, and milestone gold
- Added relic choices every 25 floors
- Rebirth now clears relics
- Offline rewards now reject bad timestamps and cannot be claimed twice

## Stage 3 progression — 2026-12-20


- Clarified the Hero screen stats and attribute buttons.
- Added a Stage 3 progression test.

## Tap skill leveling — 2026-12-20

- Tapping the fight now trains a tap skill.
- Tap skill levels raise tap damage and show on the battle hint.

## Stage 2 abilities — 2026-12-20

- Brought the four combat abilities up for Stage 2 review.
- Whirlwind now deals 150% damage to the foes in the fight.
- Ability buttons show cooldown fills, and each skill has a visible battle effect.

## Stage 1 combat — 2026-12-20

- Added attack lunges, hit recoil, and a short enemy death fade.
- Added a Stage 1 combat test.
- After director feedback, kills now show a reward pop and the next enemy slides in.
- Players can tap the fight to deal extra damage. Tap hits show in teal.

## Stage 0 layout revision — 2026-12-20

- Modernized the interface chrome while keeping the pixel-art battle scene.
- Added Inter for cleaner UI text.
- Restyled the top bar, tabs, buttons, cards, and combat panels.
- Fixed Hero screen overlap and cramped gear rows.

## Stage gate — 2026-12-20

- Added stage status and Stage 0 foundation review notes.
- Added roadmap, QA report, and game design snapshot after project inspection.
- No gameplay systems were changed in this pass.

## Alpha 0.1.2 — QA polish

### Combat and balance
- Enemy health and damage climb more slowly after the early floors.
- Each level grants more health, and clearing a floor restores more of the hero's health.
- Levels arrive sooner, so attribute points show up before the mid-teens.
- Boss retry returns to the prepare gate instead of starting the fight immediately.
- The boss gate says when the hero is already at full health.

### Rewards and gear
- The first drop is a weapon if the hero still has none.
- Empty slots are favoured until the hero has a full set.
- Auto-equip keeps upgraded gear unless a drop is clearly stronger.
- Equipped and inventory items show their upgrade rank.
- Comparisons say Better, Worse, Mixed, or Sidegrade.
- Upgrade buttons say how many materials are still needed.

### Interface
- Level-up, gold, and defeat banners stay on screen for a few seconds.
- A level-up banner is kept even if a gold reward lands on the same kill.
- Damage numbers are larger and outlined.
- Ability buttons show a short hint: Heavy hit, Slow foe, Heal, or Attack faster.
- The loot line sits fully above the combat log.
- The window fits a 768px-tall desktop, including the title bar and tab bar.

### Save and offline
- Save/load still keeps current HP, floor, gold, and gear.
- Corrupt saves are moved aside instead of being trusted.
- Offline rewards stay capped at 8 hours and include loot rolls.

## Alpha 0.1.1 — earlier polish

- Starting hero is 150 HP and 12 attack.
- Bosses preview their HP, restore the hero at the gate, enrage below 50% health, and land a heavy blow every fourth attack.
- Gear can be sold, dismantled, or upgraded with materials.
- Level-ups no longer block the dungeon.
