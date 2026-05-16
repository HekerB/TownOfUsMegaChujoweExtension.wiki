# TownOfUsMegaChujoweExtension Wiki

Welcome to the **TownOfUsMegaChujoweExtension** Wiki! This extension mod adds a massive roster of custom roles, unique modifiers, advanced settings, and a fully-featured Draft Mode to Town of Us: Mira.

Below is the complete, detailed documentation for all custom roles, modifiers, and options included in this mod.

---

## 📖 Table of Contents

- [**Crewmate Roles**](#-crewmate-roles)
  - [Falcon](#falcon)
  - [Sage](#sage)
  - [Vanisher](#vanisher)
  - [Vampire Hunter](#vampire-hunter)
  - [President](#president)
  - [Bodyguard](#bodyguard)
  - [Gardener](#gardener)
  - [Doctor](#doctor)
  - [Evoker](#evoker)
  - [Forestaller](#forestaller)
  - [Mirage](#mirage)
  - [Portalmaker](#portalmaker)
  - [Trapper](#trapper)
- [**Impostor Roles**](#-impostor-roles)
  - [Astral](#astral)
  - [Speedy](#speedy)
  - [Detonator](#detonator)
  - [Kamikaze](#kamikaze)
  - [Outlaw](#outlaw)
  - [Witch](#witch)
  - [Poisoner](#poisoner)
  - [RC-XD](#rc-xd)
  - [Wraith](#wraith)
  - [Charlatan](#charlatan)
  - [Hacker](#hacker)
  - [Injector](#injector)
- [**Neutral Roles**](#-neutral-roles)
  - [Lawyer](#lawyer)
  - [Shifter](#shifter)
  - [Bounty Hunter](#bounty-hunter)
  - [Pirate](#pirate)
  - [Pope](#pope)
  - [Vulture](#vulture)
  - [Doppelganger](#doppelganger)
  - [Pelican](#pelican)
  - [Serial Killer](#serial-killer)
  - [Shroud](#shroud)
  - [Jackal](#jackal)
  - [Arcanist](#arcanist)
- [**Modifiers**](#-modifiers)
  - [Sidekick (Recruit)](#sidekick-recruit)
  - [Child](#child)
  - [Clueless](#clueless)
  - [Drunk](#drunk)
  - [Spiteful](#spiteful)
  - [Lucky](#lucky)
  - [Publicity](#publicity)
  - [Bear Trap](#bear-trap)
  - [Bloody](#bloody)
  - [Blindspot](#blindspot)
  - [Fragile](#fragile)
  - [Ruthless](#ruthless)
  - [Shuffle](#shuffle)
  - [Misvote](#misvote)
  - [Sniper](#sniper)
  - [Death Note](#death-note)
  - [Venomous](#venomous)

---

## 🟢 Crewmate Roles

### Falcon
#### Crewmate Investigative
Zoom out the camera to see a wider area for a limited duration. Cannot be used during lights sabotage.

#### Game Options
* **Zoom Duration** - How long the camera remains zoomed out.
* **Cooldown** - Cooldown before the zoom can be used again.

---

### Sage
#### Crewmate Investigative
Compare Players Instead of Checking Alignments. Compare the alignments of other players, learning if players are friendly or enemies.

#### Game Options
* **Compare Cooldown** - Time between alignment comparisons.
* **Max Uses** - Maximum number of times alignments can be compared.

---

### Vanisher
#### Crewmate Investigative
Temporarily turn invisible to avoid detection. Neutral and Impostor roles receive a subtle warning when you are close to them.

#### Game Options
* **Vanish Duration** - How long the invisibility lasts.
* **Vanish Cooldown** - Cooldown before turning invisible again.

---

### Vampire Hunter
#### Crewmate Killing
Only appears when there are Vampires in the game. Stakes other players: if the target is a Vampire, they die; otherwise, the stake is wasted. When all Vampires die, you convert to another Crewmate role.

#### Game Options
* **Stake Cooldown** - Cooldown before staking again.
* **Max Failed Stakes** - Number of failed stakes allowed before self-killing or losing the stake ability.
* **Allow First Round Stake** - Toggle whether the Vampire Hunter can stake in the very first round.

---

### President
#### Crewmate Power
Abstain from voting in meetings to bank votes, then spend them all at once in a future meeting to swing the vote.

#### Game Options
* **Max Banked Votes** - Maximum number of votes that can be banked.

---

### Bodyguard
#### Crewmate Protective
Shield a target player. When that player is attacked, you teleport to them and eliminate the attacker, sacrificing your own life in the process.

#### Game Options
* **Shield Cooldown** - Time between shielding players.

---

### Gardener
#### Crewmate Protective
Create a protective garden perimeter. Any Crewmate standing inside the garden is shielded from physical attacks.

#### Game Options
* **Garden Cooldown** - Cooldown between planting new gardens.
* **Garden Duration** - How long a planted garden lasts.

---

### Doctor
#### Crewmate Support
Inject players with beneficial chemicals. After a short delay, they receive a random positive effect like a permanent shield, speed boost, or enhanced vision.

#### Game Options
* **Injection Cooldown** - Time between injecting players.
* **Max Injections** - Maximum number of chemical injections available.

---

### Evoker
#### Crewmate Support
Blind all killing roles, preventing them from using abilities and restricting their vision. Depending on host settings, verify whether players are killing roles or not.

#### Game Options
* **Blind Cooldown** - Time between blinds.
* **Blind Duration** - How long the blindness lasts.

---

### Forestaller
#### Crewmate Support
Complete all tasks to permanently disable sabotages while alive. Revealed in meetings after completing all tasks.

#### Game Options
* *None*

---

### Mirage
#### Crewmate Support
Place a decoy with the appearance of yourself or a random player. If anyone interacts with it, it vanishes and both sides are notified.

#### Game Options
* **Decoy Cooldown** - Time between deploying decoys.
* **Decoy Duration** - How long a decoy remains active.

---

### Portalmaker
#### Crewmate Support
Place two portals on the map. Once both are placed, any player can use them to teleport between the two locations.

#### Game Options
* **Teleport Cooldown** - Cooldown after teleporting through a portal.
* **Delay Before Teleport** - Time a player must stand in the portal to teleport.

---

### Trapper
#### Crewmate Support
Place traps on vents that immobilize players who use them. Get notifications when traps are triggered.

#### Game Options
* **Trap Cooldown** - Time between placing vent traps.
* **Max Traps** - Maximum number of active vent traps.

---

## 🔴 Impostor Roles

### Astral
#### Impostor Concealing
Phase through walls to bypass obstacles. Teleport back to your starting position after a delay. You must eliminate a target while phased to survive!

#### Game Options
* **Phase Cooldown** - Cooldown between astral phases.
* **Phase Duration** - How long the phased state lasts.

---

### Speedy
#### Impostor Concealing
Gain a permanent stackable speed boost each time you eliminate a player, up to a configurable maximum limit.

#### Game Options
* **Speed Increment** - How much speed is gained per kill.
* **Max Speed Multiplier** - Upper limit of speed boost.

---

### Detonator
#### Impostor Killing
Attach a C4 bomb to a player and detonate it manually to eliminate the target and anyone nearby.

#### Game Options
* **Plant Cooldown** - Cooldown between planting C4 bombs.
* **Max Active Bombs** - Maximum number of planted bombs at any time.

---

### Kamikaze
#### Impostor Killing
Sacrifice yourself in a massive explosion to instantly kill all nearby players in the blast radius, dying in the process.

#### Game Options
* **Detonate Radius** - The blast radius of the seppuku explosion.
* **Allow First Round Detonation** - Toggle whether detonation is allowed in the first round.

---

### Outlaw
#### Impostor Killing
After getting a kill, you enter a short frenzy window where you can kill additional players with no cooldown.

#### Game Options
* **Frenzy Duration** - The duration of the no-cooldown window after a kill.

---

### Witch
#### Impostor Killing
Cast spells on players. Spellbound players are highlighted in meetings and die after a configured number of meetings unless the Witch dies first.

#### Game Options
* **Spell Cooldown** - Time between casting spells.
* **Meetings Until Death** - Number of meetings a spellbound player survives.
* **Allow First Round Spell** - Toggle spellcasting in the first round.

---

### Poisoner
#### Impostor Power
Poison players on contact (delayed death) or use Vine to remotely kill the nearest player in range.

#### Game Options
* **Poison Cooldown** - Cooldown for contact poison.
* **Vine Cooldown** - Cooldown for remote vine kills.

---

### RC-XD
#### Impostor Power
Deploy a remote-controlled explosive toy car. Drive it around and detonate it near enemies.

#### Game Options
* **Deploy Cooldown** - Time between deploying RC-XD cars.
* **Max Deploys** - Maximum deployments per game.
* **Allow First Round Deploy** - Toggle deployment in the first round.

---

### Wraith
#### Impostor Power
Dash for a speed boost. Place a Lantern to teleport back to it and briefly turn invisible. If the Lantern expires, it leaves permanent evidence.

#### Game Options
* **Dash Cooldown** - Cooldown for the speed dash.
* **Lantern Cooldown** - Cooldown before deploying another lantern.

---

### Charlatan
#### Impostor Support
Deceive to report your own kills from any distance. Conceal to reduce the report range of nearby bodies.

#### Game Options
* **Deceive Cooldown** - Cooldown for remote self-reports.

---

### Hacker
#### Impostor Support
Download info from Admin/Cams/Vitals to charge a portable device. Jam disrupts info systems like comms sabotage. Gain jam charges from kills.

#### Game Options
* **Jam Cooldown** - Cooldown for jamming systems.

---

### Injector
#### Impostor Support
Inject players with chemical darts that apply a random positive or negative effect after a delay. Gain more darts from kills.

#### Game Options
* **Injection Cooldown** - Cooldown between injections.

---

## 🟣 Neutral Roles

### Lawyer
#### Neutral Benign
Win by keeping your assigned client from being voted out. Object to votes during meetings.

#### Game Options
* **Objections Allowed** - Number of times you can object to votes per meeting.

---

### Shifter
#### Neutral Benign
Steal another player's role at the next meeting. You can only steal Crewmate roles—attempting to shift into an Impostor or Neutral role results in your instant death.

#### Game Options
* **Shift Cooldown** - Number of meetings between shifts.

---

### Bounty Hunter
#### Neutral Evil
A Neutral Evil contract killer who must eliminate a specific number of assigned targets to win. Attempting to kill anyone other than your current target with your Hunt button results in instant Guild execution (suicide).

#### Game Options
* **BH Kill Cooldown** - Cooldown for the Hunt kill button.
* **Targets BH Has To Kill** - Total target count required for victory.
* **Allow First Round Kill** - Toggle target hunting in the first round.

---

### Pirate
#### Neutral Evil
Challenge players to Rock-Paper-Scissors duels during meetings. Win enough duels to win the game.

#### Game Options
* **Duels To Win** - Total winning duels required for victory.

---

### Pope
#### Neutral Evil
Canonize all living players, then trigger Divine Judgement—a countdown that kills everyone if it reaches zero.

#### Game Options
* **Canonize Cooldown** - Cooldown for canonizing players.
* **Judgement Duration** - Time before Divine Judgement triggers victory.

---

### Vulture
#### Neutral Evil
Eat dead bodies to win. Optionally use Scavenge for arrows pointing to corpses. Converts to a backup role if winning becomes impossible.

#### Game Options
* **Bodies To Eat** - Target number of bodies consumed for victory.

---

### Doppelganger
#### Neutral Killing
Kill players to steal their appearance and assume their identity until the next meeting.

#### Game Options
* **Kill Cooldown** - Cooldown between kills.

---

### Pelican
#### Neutral Killing
Swallow players whole to trap them in your stomach. Swallowed players are digested when a meeting is called. If you die, they escape.

#### Game Options
* **Kill Cooldown** - Cooldown between swallowing targets.

---

### Serial Killer
#### Neutral Killing
Kill everyone to win alone. Can optionally kill players in vents, but loses venting ability after.

#### Game Options
* **Kill Cooldown** - Cooldown between kills.

---

### Shroud
#### Neutral Killing
Mark a player with a deadly shroud trap. Anyone who interacts with the marked player dies. If no one does, the marked player dies at the meeting.

#### Game Options
* **Shroud Cooldown** - Cooldown before placing shroud traps.

---

### Jackal
#### Neutral Killing
A solo killer whose objective is to eliminate all other players. Can recruit a Crewmate or Neutral as their **Sidekick (Recruit)**, linking their life and team victory.

#### Game Options
* **Kill Cooldown** - Cooldown between kills.
* **Recruit Sidekick** - Toggle whether the Jackal is allowed to recruit a Sidekick.

---

### Arcanist
#### Neutral Outlier
Draw Tarot cards from a custom deck of 22 unique cards (such as Death, The Devil, The Moon, and The Fool) to cast powerful spells, manipulate players, trigger events, or gain personal traits.

#### Game Options
* **Deck Size** - Number of tarot cards in the deck (3 - 15).
* **Draw Cooldown** - Cooldown between drawing cards.

---

## 🟡 Modifiers

### Sidekick (Recruit)
#### Neutral Modifier
Recruited by the Jackal. Becomes a member of the Jackal team, sharing their win condition and lifelink (if one dies, the other does too).

#### Game Options
* *None*

---

### Child
#### Universal Modifier (Passive)
While underage, you cannot be killed. You age over time. Once adult, you lose protection.

#### Game Options
* **Adult Age Threshold** - Time required to reach adulthood and lose protection.

---

### Clueless
#### Universal Modifier (Passive)
Removes all task guidance (task list, arrows, map locations). Tasks still work normally.

#### Game Options
* *None*

---

### Drunk
#### Universal Modifier (Passive)
Movement controls are inverted for a set number of meetings.

#### Game Options
* **Drunk Duration (Meetings)** - Number of meetings where controls remain inverted.

---

### Spiteful
#### Universal Modifier (Passive)
When voted out, everyone who voted for you receives a negative effect (lower vision, slowness, or increased cooldowns).

#### Game Options
* *None*

---

### Lucky
#### Impostor Modifier (Passive)
After each kill, your kill cooldown is randomized between a configured min and max.

#### Game Options
* **Min/Max Cooldown** - Cooldown boundaries.

---

### Publicity
#### Crewmate Modifier (Passive)
See the real, un-colored votes of all players during meetings.

#### Game Options
* *None*

---

### Bear Trap
#### Crewmate Modifier (Postmortem)
Freeze your killer in place when they eliminate you. While trapped, they cannot move or report the body.

#### Game Options
* **Trap Duration** - Number of seconds the killer remains frozen.

---

### Bloody
#### Crewmate Modifier
Leaves a trail of red footprints on the map after dying. The trail follows the killer for a configurable duration.

#### Game Options
* **Trail Duration** - How long the footprint trail lasts.

---

### Blindspot
#### Crewmate Modifier
Viewing security cameras does not cause the red camera indicator light to turn on, allowing stealthy surveillance.

#### Game Options
* *None*

---

### Fragile
#### Universal Modifier
Has a random chance to break (die instantly with a glass-breaking sound effect) when any other player interacts with them.

#### Game Options
* **Chance to Break** - Probability (0-100%) of breaking per interaction.

---

### Ruthless
#### Impostor Modifier
Your attacks bypass Medic shields, Guardian Angel protections, and Survivor vests.

#### Game Options
* *None*

---

### Shuffle
#### Universal Modifier
Press a button to instantly teleport every living player to a random other player's position, causing ultimate chaos.

#### Game Options
* **Shuffle Cooldown** - Cooldown between shuffles.

---

### Misvote
#### Universal Modifier
Always casts a random vote, even when skipping, removing the vote from the original target.

#### Game Options
* *None*

---

### Sniper
#### Neutral Killing Modifier
Allows you to kill from much farther away without teleporting to the target.

#### Game Options
* **Sniper Distance Multiplier** - Multiplier applied to kill range.

---

### Death Note
#### Neutral Modifier (Utility)
Find a notebook near a vent. Write a player's name to curse them with a delayed heart attack death.

#### Game Options
* *None*

---

### Venomous
#### Neutral Killing Modifier
After a set amount of time, the body of a player you killed will completely rot away, preventing it from being reported.

#### Game Options
* **Rot Time** - Seconds before a corpse completely rots.
