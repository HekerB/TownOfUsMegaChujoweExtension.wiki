# Town of Us Mega Chujowe Extension — Roles & Modifiers

---

## Contents

| **Impostor Roles** | **Crewmate Roles** | **Neutral Roles** | **Modifiers** |
| --- | --- | --- | --- |
| [Astral](#astral) | [Falcon](#falcon) | [Lawyer](#lawyer) | [Child](#child) |
| [Speedy](#speedy) | [Sage](#sage) | [Shifter](#shifter) | [Clueless](#clueless) |
| [Detonator](#detonator) | [Vanisher](#vanisher) | [Bounty Hunter](#bounty-hunter) | [Death Note](#death-note) |
| [Kamikaze](#kamikaze) | [Vampire Hunter](#vampire-hunter) | [Pirate](#pirate) | [Drunk](#drunk) |
| [Outlaw](#outlaw) | [President](#president) | [Pope](#pope) | [Spiteful](#spiteful) |
| [Witch](#witch) | [Bodyguard](#bodyguard) | [Vulture](#vulture) | [Lucky](#lucky) |
| [Poisoner](#poisoner) | [Gardener](#gardener) | [Doppelganger](#doppelganger) | [Venomous](#venomous) |
| [RC-XD](#rc-xd) | [Doctor](#doctor) | [Pelican](#pelican) | [Publicity](#publicity) |
| [Wraith](#wraith) | [Evoker](#evoker) | [Serial Killer](#serial-killer) | |
| [Charlatan](#charlatan) | [Forestaller](#forestaller) | [Shroud](#shroud) | |
| [Hacker](#hacker) | [Mirage](#mirage) | [Arcanist](#arcanist) | |
| [Injector](#injector) | [Portalmaker](#portalmaker) | [Infiltrator](#infiltrator) | |
| | [Trapper](#trapper) | | |

---

## Roles

## Crewmate Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Falcon_Role_Icon.png" /> Falcon
#### **Crewmate Investigative**

The Falcon is an investigative Crewmate who can mark players to track their movements. Whenever a marked target performs actions or moves through the map, the Falcon receives visual indicators.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Falcon Cooldown | The cooldown on the place-mark button | Time | 20s |
| Mark Duration | How long the mark remains active on the target | Time | 15s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Sage_Icon.png" /> Sage
#### **Crewmate Investigative**

The Sage can read vital signs or commune with the deceased to identify alignments. By performing scans at crime scenes or directly on living targets, they can gather clues about the killer.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Scan Cooldown | Cooldown between alignment scans | Time | 30s |
| Max Scans | The maximum number of scans allowed per round | Number | 3 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Vanisher_Role_Icon.png" /> Vanisher
#### **Crewmate Investigative**

The Vanisher is a Crewmate Swooper. You can Vanish to turn completely invisible and stealthily observe suspects. Any bad players (Impostors or Neutrals) within your radius receive a subtle warning that a Vanisher is nearby.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Vanish Cooldown | Time before you can vanish again | Time | 30s |
| Vanish Duration | Time you remain invisible | Time | 10s |
| Max Uses | Limit on vanishes per round | Number | 3 |
| Detection Enabled | Toggle if bad players get a warning circle | Toggle | True |
| Detection Radius | Size of the warning detection radius | Multiplier | 1.0x |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/VampireHunter_Role_Icon.png" /> Vampire Hunter
#### **Crewmate Killing**

Armed with stakes, the Vampire Hunter can shoot suspects. If they shoot a Vampire or an Impostor, the target dies. If they shoot an innocent Crewmate, they commit suicide.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Stake Cooldown | Cooldown between stake shots | Time | 25s |
| Stake Count | Number of stakes the Hunter starts with | Number | 2 |
| Suicide On Misfire | Whether shooting a Crewmate kills the Hunter | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/President_Role_Icon.png" /> President
#### **Crewmate Power**

The President has a custom Vote Bank. During meetings, they can choose to **Abstain** to save their votes. Accumulated votes can then be spent all at once in subsequent meetings to force a vote out.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Starting Vote Bank | Number of votes in the bank at the start | Number | 1 |
| Max Vote Bank | Maximum votes that can be stored | Number | 5 |
| Votes Gained Per Abstain | How many bonus votes are added when abstaining | Number | 1 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Bodyguard_Icon.png" /> Bodyguard
#### **Crewmate Protective**

The Bodyguard can shield a target player. If that player is attacked, the Bodyguard instantly teleports to them, kills the attacker, but perishes in the process.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Shield Cooldown | Time between applying shields | Time | 30s |
| Shield Duration | How long the protective shield lasts | Time | 15s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Gardener_Role_Icon.png" /> Gardener
#### **Crewmate Protective**

The Gardener plants protective garden zones on the map. Any player standing inside the garden is fully protected from attacks. If an attack is blocked, the Gardener receives an anonymous notification.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Garden Cooldown | Cooldown between planting gardens | Time | 35s |
| Garden Duration | How long the garden zone remains active | Time | 12s |
| Notify Attack Blocked | Toggle if the Gardener gets notified about blocked kills | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Doctor_Role_Icon.png" /> Doctor
#### **Crewmate Support**

The Doctor can inject chemicals into players. After a short delay, the target receives a random beneficial boost: a speed increase, a permanent shield, or enhanced vision.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Injection Cooldown | Cooldown before injecting another target | Time | 25s |
| Shield Weight | Chance for the boost to be a shield | Percentage | 33% |
| Speed Weight | Chance for the boost to be speed | Percentage | 33% |
| Vision Weight | Chance for the boost to be enhanced vision | Percentage | 34% |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Evoker_Role_Icon.png" /> Evoker
#### **Crewmate Support**

The Evoker casts a verification circle on players during meetings. If a player is verified, their true role is revealed to the Evoker.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Verify Cooldown | Cooldown between verification attempts | Time | 25s |
| Max Verifications | Limit of verification attempts per game | Number | 2 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Forestaller_Role_Icon.png" /> Forestaller
#### **Crewmate Support**

The Forestaller has the unique ability to delay meetings or prevent reports for a short duration, buying the Crew more time to complete tasks or escape danger.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Delay Duration | Time added to emergency or report delay | Time | 10s |
| Forestall Cooldown | Time before the ability can be used again | Time | 40s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Mirage_Role_Icon.png" /> Mirage
#### **Crewmate Support**

The Mirage places a decoy clone of themselves or a random player. If anyone interacts with the decoy, it vanishes instantly and both the Mirage and the interacting player receive notifications.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Decoy Cooldown | Time between placing decoys | Time | 30s |
| Decoy Duration | How long the clone remains on the map | Time | 15s |
| Lookout Notification | Toggle if a chat alert is shown at the start of the next meeting | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/PortalMaker.png" /> Portalmaker
#### **Crewmate Support**

The Portalmaker is a Crewmate that can place two portals on the map. Press Place Portal to start a 3-second channel; the portal is placed where you stood when you clicked. Once both portals are placed, any player (including the Portalmaker) can use them to teleport between the two locations.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Place Portal Cooldown | The cooldown on the place-portal button | Time | 20s |
| Use Portal Cooldown | The cooldown on the use-portal button | Time | 10s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Trapper_Role_Icon.png" /> Trapper
#### **Crewmate Support**

The Trapper places traps on vents. If an Impostor or Neutral uses a trapped vent, they are immobilized inside the vent and the Trapper is notified of the room where it occurred.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Trap Cooldown | Cooldown between trap deployments | Time | 25s |
| Trap Duration | How long the target remains immobilized | Time | 5s |
| Max Traps | Limit of traps active simultaneously | Number | 3 |

---

## Impostor Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Astral_Role_Icon.png" /> Astral
#### **Impostor Concealing**

The Astral Impostor can project themselves into an astral form to roam the map freely and perform actions remotely while their physical body remains hidden.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Astral Cooldown | Cooldown before projecting | Time | 30s |
| Astral Duration | How long you can remain in astral form | Time | 10s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Speedy_Role_Icon.png" /> Speedy
#### **Impostor Concealing**

The Speedy Impostor can activate a temporary adrenaline surge, dramatically increasing their movement speed to pull off quick kills and escape.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Boost Multiplier | Speed increase factor | Multiplier | 1.5x |
| Boost Duration | How long the speed boost lasts | Time | 5s |
| Boost Cooldown | Time before boosting again | Time | 25s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Detonator_Role_Icon.png" /> Detonator
#### **Impostor Killing**

The Detonator attaches C4 charges to players. Once attached, they can detonate all active charges from a distance, killing the targets.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Attach Cooldown | Cooldown to plant C4 on a victim | Time | 25s |
| Detonation Range | Distance from which bombs can be triggered | Multiplier | 1x |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Kamikaze_Role_Icon.png" /> Kamikaze
#### **Impostor Killing**

The Kamikaze Impostor can self-destruct, creating a massive explosion that kills themselves and all players in their immediate vicinity.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Explosion Radius | Distance affected by the suicide blast | Multiplier | 1x |
| Charge Cast Time | Delay before detonation | Time | 3s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Outlaw_Role_Icon.png" /> Outlaw
#### **Impostor Killing**

The Outlaw is a sniper Impostor who can shoot targets from long range, bypassing physical walls and obstacles.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Snipe Cooldown | Cooldown between shots | Time | 30s |
| Snipe Range | Distance from which they can shoot | Multiplier | 1.5x |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Witch_Role_Icon.png" /> Witch
#### **Impostor Killing**

The Witch curses players during the round. When a meeting starts, all cursed players perish instantly.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Hex Cooldown | Cooldown to curse a target | Time | 25s |
| Max Hexes Per Round | Limit on curses applied per round | Number | 2 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Poisoner_Icon.png" /> Poisoner
#### **Impostor Power**

The Poisoner poisons targets. Victims do not die immediately; instead, they are poisoned and die after a configurable delay, allowing the Poisoner to create alibis.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Poison Cooldown | Cooldown to apply poison | Time | 25s |
| Time to Die | Delay before the poisoned player perishes | Time | 15s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/RC-XD_Icon.png" /> RC-XD
#### **Impostor Power**

The RC-XD Impostor deploys a remote-controlled explosive toy car. They drive the car around the map and detonate it near targets to eliminate them. Driving sounds are ripped directly from Sidemen videos.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Deploy Cooldown | Cooldown to release the car | Time | 30s |
| RC-XD Battery | Operating duration of the car | Time | 15s |
| Explosion Range | Blast radius of the RC car | Multiplier | 1.2x |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Wraith_Role_Icon.png" /> Wraith
#### **Impostor Power**

The Wraith can enter a ghost-like phase, allowing them to pass through solid walls, closed doors, and turn invisible for a brief period.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Phase Cooldown | Cooldown before phasing | Time | 35s |
| Phase Duration | How long the phase lasts | Time | 8s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Charlatan_Role_Icon.png" /> Charlatan
#### **Impostor Support**

The Charlatan can swap the names and colors of two players during the round, creating confusion and misdirection for the crew.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Swap Cooldown | Cooldown to perform swaps | Time | 25s |
| Swap Duration | How long the name/color swap lasts | Time | 15s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Hacker_Role.png" /> Hacker
#### **Impostor Support**

The Hacker has remote access to map vitals and admin systems, allowing them to monitor player coordinates and statuses at any time.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Hacking Cooldown | Cooldown before hacking systems | Time | 25s |
| Hack Duration | How long the remote systems feed remains active | Time | 10s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Injector_Role_Icon.png" /> Injector
#### **Impostor Support**

The Injector injects targets with random negative or positive status effects, disrupting their controls, speed, or vision.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Injection Cooldown | Cooldown between injections | Time | 25s |
| Starting Injections | Initial injection charges | Number | 3 |

---

## Neutral Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Lawyer_Role_Icon.png" /> Lawyer
#### **Neutral Benign**

The Lawyer is assigned a client (an Impostor or Neutral). The Lawyer wins if their client survives and wins the game. If the client gets voted out, the Lawyer loses. The Lawyer can use an **Objection** during meetings to clear votes from their client and force players to vote again.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Win Mode | How the Lawyer wins (Win with Client / Steal Win) | Enum | Win with Client |
| Objection Prevents Same Vote | Whether players are blocked from voting the same way after an objection | Toggle | True |
| Can See Client Role | Whether the Lawyer knows their client's exact role | Toggle | True |
| Die on Client Death | Whether the Lawyer perishes when their client dies | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Shifter_Role_Icon.png" /> Shifter
#### **Neutral Benign**

The Shifter starts without a role and must target a player during the round. At the next meeting, they steal the target's role. If the Shifter attempts to steal a non-Crewmate role (Impostor/Neutral), they commit suicide.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Shift Cooldown | Cooldown to target a player | Time | 25s |
| Can Shift Neutral Benign | Allow shifting with other Neutral Benign roles | Toggle | False |
| Shifted Player Becomes | Role assigned to the shifted victim | Enum | Amnesiac |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/BountyHunter_Role_Icon.png" /> Bounty Hunter
#### **Neutral Evil**

The Bounty Hunter is assigned targets. The Bounty Hunter can only kill their assigned targets. They must eliminate all targets to win the game.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Target Cooldown | Cooldown between target switches | Time | 30s |
| Target Kill Range | Kill range on assigned target | Multiplier | 1x |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Pirate_Role_Icon.png" /> Pirate
#### **Neutral Evil**

The Pirate challenges players to Rock-Paper-Scissors duels during meetings. Winning a configured number of duels wins them the game.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Duels to Win | Required wins to achieve victory | Number | 3 |
| Block Target Voting | Prevent challenged players from voting normally | Toggle | False |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Pope_Role_Icon.png" /> Pope
#### **Neutral Evil**

The Pope canonizes players to build their congregation. Once everyone is canonized, they trigger **Divine Judgement**, starting a countdown. If it reaches zero, everyone dies and the Pope wins.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Canonize Cooldown | Cooldown between canonizations | Time | 25s |
| Judgement Countdown | Length of the countdown timer | Time | 10s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Vulture_Icon.png" /> Vulture
#### **Neutral Evil**

The Vulture must search for and consume dead bodies on the map. Consuming a set number of bodies wins the game.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Bodies to Eat | Required body consumption count | Number | 3 |
| Scavenge Arrow | Toggle direction arrows pointing to dead bodies | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Doppelganger_Icon.png" /> Doppelganger
#### **Neutral Killing**

The Doppelganger kills a player and instantly takes on their name, color, and cosmetics until the next meeting, leaving the body behind.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Doppelganger Cooldown | Kill cooldown | Time | 25s |
| Steal Duration | How long you maintain the stolen appearance | Time | 15s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Pelican_Role_Icon.png" /> Pelican
#### **Neutral Killing**

The Pelican swallows players whole to trap them in their stomach. Swallowed targets are digested when a meeting is called. If the Pelican dies, swallowed players are released safely.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Can Eat Through Shields | Toggle if Pelican swallows bypass Medic/Warden/Bodyguard shields | Toggle | False |
| Can Use Map While Eaten | Toggle if swallowed players can view maps/minigames | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/SerialKiller_Role_Icon.png" /> Serial Killer
#### **Neutral Killing**

The Serial Killer must eliminate all other players to win alone. They can pull off vent kills, though this restricts their venting ability afterwards.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Kill from Vent | Enable/disable vent kills | Toggle | True |
| Escape Usages | Number of auto-exit and manual escape usages after a vent kill | Number | 2 |
| Kill Cooldown Reduction | Reduce kill cooldown after successful eliminations | Toggle | False |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Shroud_Role_Icon.png" /> Shroud
#### **Neutral Killing**

The Shroud marks players with a trap. If another player interacts with the marked victim, they die. If no one interacts, the marked player dies when the meeting starts.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Trap Duration | Duration of the shroud mark | Time | 15s |
| Shroud Cooldown | Cooldown before marking again | Time | 25s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Arcanist_Role_Icon.png" /> Arcanist
#### **Neutral Outlier**

The Arcanist draws Tarot cards from their deck, each with a unique effect that changes stats, gives Death Notes, changes roles, or triggers instant death.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Card Cooldown | Cooldown between card draws | Time | 30s |
| Deck Size | Total cards in the deck | Number | 10 |
| Allow Duplicate Roles | Allow duplicate roles from high priestess card | Toggle | False |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Jackal_Role_Icon.png" /> Infiltrator
#### **Neutral Outlier**

The Infiltrator recruits two sidekicks from opposing teams. While recruits are alive, the Infiltrator is protected by a silent shield. The Infiltrator can only kill after all sidekicks have died. If the Infiltrator dies, all sidekicks perish via Lifelink.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Shield While Recruits Alive | Toggle protection shield | Toggle | True |
| Lifelink Death | Toggle if sidekicks die when the Infiltrator dies | Toggle | True |
| Kill Cooldown | Cooldown for killing (unlocked after recruits die) | Time | 25s |

---

## Modifiers

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Child_Modifier_Icon.png" /> Child
#### **Universal Modifier**

The Child is protected from being killed. They grow older every few seconds. Once they reach adulthood, they lose their protection.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Child Amount | How many Child modifiers can be assigned | Number | 1 |
| Child Chance | Probability of assignment | Percentage | 50% |
| Adult Age | Target age to reach adulthood | Number | 18 |
| Growth Interval | Seconds per age increase | Time | 5s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Clueless_Modifier_Icon.png" /> Clueless
#### **Universal Modifier**

The Clueless modifier hides all task locations, task list indicators, and arrow guidance from the affected player.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Clueless Amount | How many Clueless modifiers can be assigned | Number | 1 |
| Clueless Chance | Probability of assignment | Percentage | 50% |
| Censor Type | Format of task text censorship | Enum | White Bars |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Death_Note_Icon.png" /> Death Note
#### **Neutral Killing Modifier**

Grants the ability to write a custom Death Note that is displayed to all players when the victim's body is reported.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Death Note Amount | How many players get Death Note | Number | 1 |
| Death Note Chance | Probability of assignment | Percentage | 50% |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Drunk_Modifier_Icon.png" /> Drunk
#### **Universal Modifier**

Distorts player movement controls, screen visibility, or speed, simulating a drunken state.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Drunk Amount | How many Drunk modifiers can be assigned | Number | 1 |
| Drunk Chance | Probability of assignment | Percentage | 50% |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Spiteful_Modifier_Icon.png" /> Spiteful
#### **Universal Modifier**

Triggers negative status effects (blindness, slowness) on players who vote out the modifier owner during meetings.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Spiteful Amount | How many Spiteful modifiers can be assigned | Number | 1 |
| Spiteful Chance | Probability of assignment | Percentage | 50% |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Lucky_Modifier_Icon.png" /> Lucky
#### **Impostor Modifier**

Randomizes the owner's kill cooldown between a set minimum and maximum range after each kill.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Lucky Amount | How many Lucky modifiers can be assigned | Number | 1 |
| Lucky Chance | Probability of assignment | Percentage | 50% |
| Min Kill Cooldown | Minimum cooldown boundary | Time | 10s |
| Max Kill Cooldown | Maximum cooldown boundary | Time | 30s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Venomous_Modifier_Icon.png" /> Venomous
#### **Universal Modifier**

A modifier for Neutral Killing roles. When they eliminate a player, the body rots away, preventing reporting.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Venomous Amount | How many Venomous modifiers can be assigned | Number | 1 |
| Venomous Chance | Probability of assignment | Percentage | 50% |
| Time Before Rot | Delay before body disappears | Time | 5s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Publicity_Modifier_Icon.png" /> Publicity
#### **Crewmate Modifier**

Broadcasts the player's role or actions to the lobby feed, sacrificing anonymity for trust.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Publicity Amount | How many Publicity modifiers can be assigned | Number | 1 |
| Publicity Chance | Probability of assignment | Percentage | 50% |
| Show Role on Action | Toggle public feed logs | Toggle | True |
