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

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Falcon_Role_Icon.png" />Falcon
#### **Crewmate Investigative**

The Falcon is an investigative Crewmate who can mark players to track their movements. Whenever a marked target performs actions or moves through the map, the Falcon receives visual indicators.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Falcon Cooldown | Cooldown before the zoom can be used again | Time | 25s |
| Zoom Duration | How long the camera remains zoomed out | Time | 10s |
| Zoom Distance | Camera zoom multiplier distance | Multiplier | 6.0x |
| Max Uses | Maximum number of zooms allowed per round | Number | 0 (Unlimited) |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Sage_Icon.png" />Sage
#### **Crewmate Investigative**

The Sage can read vital signs or commune with the deceased to identify alignments. By performing scans at crime scenes or directly on living targets, they can gather clues about the killer.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Scan Cooldown | Cooldown between alignment scans | Time | 20s |
| Max Compares | The maximum number of alignment compares allowed per game | Number | 5 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Vanisher_Role_Icon.png" />Vanisher
#### **Crewmate Investigative**

The Vanisher is a Crewmate Swooper. You can Vanish to turn completely invisible and stealthily observe suspects. Any bad players (Impostors or Neutrals) within your radius receive a subtle warning that a Vanisher is nearby.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Vanish Cooldown | Time before you can vanish again | Time | 25s |
| Vanish Duration | Time you remain invisible | Time | 10s |
| Max Uses | Limit on vanishes per round | Number | 0 (Unlimited) |
| Detection Enabled | Toggle if bad players get a warning circle | Toggle | True |
| Detection Radius | Size of the warning detection radius | Multiplier | 5.0x |
| Notification Cooldown | Time between warning notifications | Time | 5s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/VampireHunter_Role_Icon.png" />Vampire Hunter
#### **Crewmate Killing**

Armed with stakes, the Vampire Hunter can shoot suspects. If they shoot a Vampire or an Impostor, the target dies. If they shoot an innocent Crewmate, they commit suicide.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Stake Cooldown | Cooldown between stake shots | Time | 25s |
| Max Failed Stakes | Number of failed stakes allowed before self-killing | Number | 5 |
| Can Self Report | Allow the Hunter to self-report bodies | Toggle | True |
| Can Stake Round One | Allow staking in the first round | Toggle | False |
| Self Kill On Failure | Toggle if Hunter dies immediately on a failed stake | Toggle | False |
| Min Vampires | Minimum number of vampires required for the role to spawn | Number | 2 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/President_Role_Icon.png" />President
#### **Crewmate Power**

The President has a custom Vote Bank. During meetings, they can choose to **Abstain** to save their votes. Accumulated votes can then be spent all at once in subsequent meetings to force a vote out.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Starting Vote Bank | Number of votes in the bank at the start | Number | 2 |
| Max Vote Bank | Maximum votes that can be stored | Number | 10 |
| Votes Gained Per Abstain | How many bonus votes are added when abstaining | Number | 1 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Bodyguard_Icon.png" />Bodyguard
#### **Crewmate Protective**

The Bodyguard can shield a target player. If that player is attacked, the Bodyguard instantly teleports to them, kills the attacker, but perishes in the process.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Dies After Kill | Toggle whether the bodyguard dies after protecting a target | Toggle | True |
| Only Target Attacker | Shield only targets attacks from enemies | Toggle | True |
| Show Backlash Arrow | Show direction indicator arrow towards the attacker | Toggle | True |
| Green Name On Attacker | Attacker name appears green for the bodyguard | Toggle | True |
| Backlash Window | Duration of the backlash arrow tracking | Time | 10s |
| Kill Window | Timeframe during which bodyguard can eliminate the threat | Time | 8s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Gardener_Role_Icon.png" />Gardener
#### **Crewmate Protective**

The Gardener plants protective garden zones on the map. Any player standing inside the garden is fully protected from attacks. If an attack is blocked, the Gardener receives an anonymous notification.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Garden Cooldown | Cooldown between planting gardens | Time | 20s |
| Max Gardens | Maximum number of active gardens allowed | Number | 5 |
| Garden size | Radius of the planted garden zone | Multiplier | 0.25x |
| Gardens Removed After Round | Gardens disappear after a meeting ends | Toggle | True |
| Get Uses From Tasks | Earn additional garden uses by completing tasks | Toggle | False |
| Garden Feedback | Notify the Gardener when a kill is blocked | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Doctor_Role_Icon.png" />Doctor
#### **Crewmate Support**

The Doctor can inject chemicals into players. After a short delay, the target receives a random beneficial boost: a speed increase, a permanent shield, or enhanced vision.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Injection Cooldown | Cooldown before injecting another target | Time | 30s |
| Effect Delay | Time before the chemical effect activates | Time | 3s |
| Effect Duration | Duration of the boost effect | Time | 30s |
| Initial Uses | Number of chemical darts Doctor starts with | Number | 3 |
| Can Give Negative Effects | Toggle chance for injection to cause side-effects | Toggle | False |
| Doctor Sees Shield | Doctor can see active shield visuals | Toggle | True |
| Target Sees Shield | Target player can see their own shield visuals | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Evoker_Role_Icon.png" />Evoker
#### **Crewmate Support**

The Evoker casts a verification circle on players during meetings. If a player is verified, their true role is revealed to the Evoker.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Blind Duration | How long the blindness flash lasts on killers | Time | 8s |
| Blind Cooldown | Cooldown between blind casts | Time | 37.5s |
| Crew Killers Blinded | Toggle if Crewmate killers (like VH) are blinded too | Toggle | False |
| Cant Verify | Disable meeting verification, making it a pure utility role | Toggle | False |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Forestaller_Role_Icon.png" />Forestaller
#### **Crewmate Support**

The Forestaller has the unique ability to delay meetings or prevent reports for a short duration, buying the Crew more time to complete tasks or escape danger.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Extra Short Tasks | Number of short tasks assigned to Forestaller | Number | 1 |
| Extra Long Tasks | Number of long tasks assigned to Forestaller | Number | 1 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Mirage_Role_Icon.png" />Mirage
#### **Crewmate Support**

The Mirage places a decoy clone of themselves or a random player. If anyone interacts with the decoy, it vanishes instantly and both the Mirage and the interacting player receive notifications.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Decoy Cooldown | Time between placing decoys | Time | 25s |
| Initial Uses | Total number of decoys available (0 is unlimited) | Number | 0 (Unlimited) |
| Reveal Interactor Role | Decoy trigger reveals the role of whoever popped it | Toggle | False |
| Arrow Time | How long the tracking arrow stays active after decoy pops | Time | 6s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/PortalMaker.png" />Portalmaker
#### **Crewmate Support**

The Portalmaker is a Crewmate that can place two portals on the map. Press Place Portal to start a channel; the portal is placed where you stood when you clicked. Once both portals are placed, any player (including the Portalmaker) can use them to teleport between the two locations.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Portal Cooldown | Cooldown to deploy a portal | Time | 15s |
| Teleport Cooldown | Cooldown before using a portal again | Time | 20s |
| Placement Delay | Channeling duration when deploying a portal | Time | 5s |
| Portal Uses | Number of portal sets available | Number | 2 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Trapper_Role_Icon.png" />Trapper
#### **Crewmate Support**

The Trapper places traps on vents. If an Impostor or Neutral uses a trapped vent, they are immobilized inside the vent and the Trapper is notified of the room where it occurred.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Trap Cooldown | Cooldown between trap deployments | Time | 25s |
| Max Traps | Limit of traps active simultaneously | Number | 3 |
| Trap Targets | Which factions can trigger the trap | Enum | Impostors and Neutrals |
| Arrow Target | What the tracking arrow points to (Vent / Person) | Enum | Vent |
| Trap Duration | How long the target remains immobilized | Time | 4s |
| Arrow Duration | How long the warning arrow is shown to the Trapper | Time | 4.5s |
| Trap Rounds Last | Number of rounds a vent trap remains active | Number | 3 |

---

## Impostor Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Astral_Role_Icon.png" />Astral
#### **Impostor Concealing**

The Astral Impostor can project themselves into an astral form to roam the map freely and perform actions remotely while their physical body remains hidden.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Astral Cooldown | Cooldown before projecting | Time | 30s |
| Astral Duration | How long you can remain in astral form | Time | 15s |
| Teleport Invisibility Enabled | Turns invisible briefly after teleporting back to physical form | Toggle | True |
| Teleport Invisibility Duration | Duration of the physical form invisibility | Time | 5s |
| Die If No Kill During Phase | Dying if phase expires without achieving a kill | Toggle | True |
| Can Vent | Allow venting | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Speedy_Role_Icon.png" />Speedy
#### **Impostor Concealing**

The Speedy Impostor can activate a temporary adrenaline surge, dramatically increasing their movement speed to pull off quick kills and escape.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Boost Multiplier | Speed increase factor | Multiplier | 2.0x |
| Boost Duration | How long the speed boost lasts | Time | 10s |
| Boost Cooldown | Time before boosting again | Time | 20s |
| Can Vent | Allow venting | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Detonator_Role_Icon.png" />Detonator
#### **Impostor Killing**

The Detonator attaches C4 charges to players. Once attached, they can detonate all active charges from a distance, killing the targets.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Attach Cooldown | Cooldown to plant C4 on a victim | Time | 25s |
| Detonation Range | Distance from which bombs can be triggered | Multiplier | 0.2x |
| Max Kills | Maximum kills from a single detonation | Number | 3 |
| Can Vent | Allow venting | Toggle | True |
| Manual Detonate Delay | Delay before detonation button becomes clickable after plant | Time | 10s |
| Attach Duration | Required close-proximity range to plant C4 | Time | 1.0s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Kamikaze_Role_Icon.png" />Kamikaze
#### **Impostor Killing**

The Kamikaze Impostor can self-destruct, creating a massive explosion that kills themselves and all players in their immediate vicinity.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Explosion Radius | Distance affected by the suicide blast | Multiplier | 0.2x |
| Max Kills | Limit on players eliminated in the blast | Number | 3 |
| Show Radius Indicator | Display a circle showing the blast area | Toggle | True |
| Can Suicide First Round | Allow detonation in the first round | Toggle | False |
| Can Vent | Allow venting | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Outlaw_Role_Icon.png" />Outlaw
#### **Impostor Killing**

The Outlaw is a sniper Impostor who can shoot targets from long range, bypassing physical walls and obstacles.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Kill Cooldown | Cooldown between sniper shots | Time | 25s |
| Double Kill Window | Time window after a kill during which cooldown is reduced | Time | 3s |
| Bonus Kills | Extra bullets loaded per reload | Number | 1 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Witch_Role_Icon.png" />Witch
#### **Impostor Killing**

The Witch curses players during the round. When a meeting starts, all cursed players perish instantly.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Hex Cooldown | Cooldown to curse a target | Time | 32.5s |
| Additional Cooldown | Extra cooldown added per hex cast | Time | 2.5s |
| Spell Casting Duration | Delay required to hex a victim | Time | 2s |
| Meetings Until Death | Meetings survival limit for spellbound victims | Number | 1 |
| Can Spell First Round | Allow hexing in the first round | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Poisoner_Icon.png" />Poisoner
#### **Impostor Power**

The Poisoner poisons targets. Victims do not die immediately; instead, they are poisoned and die after a configurable delay, allowing the Poisoner to create alibis.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Poison Cooldown | Cooldown to apply contact poison | Time | 25s |
| Vine Cooldown | Cooldown for remote vine poison kills | Time | 30s |
| Can Vent | Allow venting | Toggle | True |
| Poison Duration | Delay before contact poison kills victim | Time | 5s |
| Vine Duration | Delay before vine poison kills victim | Time | 3s |
| Vine Range | Distance for the remote vine attack | Multiplier | 5.0x |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/RC-XD_Icon.png" />RC-XD
#### **Impostor Power**

The RC-XD Impostor deploys a remote-controlled explosive toy car. They drive the car around the map and detonate it near targets to eliminate them. Driving sounds are ripped directly from Sidemen videos.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Deploy Cooldown | Cooldown to release the car | Time | 30s |
| RC-XD Battery | Operating duration of the car | Time | 10s |
| Explosion Range | Blast radius of the RC car | Multiplier | 0.2x |
| Max Kills | Maximum kills from one car explosion | Number | 3 |
| Max Speed | Driving speed multiplier of the car | Multiplier | 4.5x |
| Allow Early Detonation | Let the player detonate manually before battery drains | Toggle | True |
| Can Use In First Round | Allow deploying in the first round | Toggle | False |
| Can Vent | Allow venting | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Wraith_Role_Icon.png" />Wraith
#### **Impostor Power**

The Wraith can enter a ghost-like phase, allowing them to pass through solid walls, closed doors, and turn invisible for a brief period.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Dash Cooldown | Cooldown for the speed dash | Time | 30s |
| Lantern Cooldown | Cooldown before deploying another teleport lantern | Time | 20s |
| Can Use Lantern | Enable/disable lantern teleportation | Toggle | True |
| Can Vent | Allow venting | Toggle | True |
| Dash Duration | How long the speed dash lasts | Time | 3.5s |
| Lantern Duration | Lifespan of the deployed lantern | Time | 10s |
| Invisible Duration | How long the Wraith remains invisible after teleport | Time | 3.1s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Charlatan_Role_Icon.png" />Charlatan
#### **Impostor Support**

The Charlatan can swap the names and colors of two players during the round, creating confusion and misdirection for the crew.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Swap Cooldown | Cooldown to perform appearance swap | Time | 10s |
| Max Swaps | Limit of swaps allowed per round | Number | 0 (Unlimited) |
| Swap Duration | Duration of the name/color swap | Time | 2.5s |
| Reset Cooldowns Together | Resets both kill and swap cooldowns at the same time | Toggle | True |
| Deceive Enabled | Enables the Charlatan's deception ability | Toggle | True |
| Deceive Base Duration | How long deception effects remain active | Time | 15s |
| Deceive Duration Per Kill | Adds extra deception duration per successful kill | Time | 2.5s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Hacker_Role.png" />Hacker
#### **Impostor Support**

The Hacker has remote access to map vitals and admin systems, allowing them to monitor player coordinates and statuses at any time.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Jam Cooldown | Cooldown to jam system information | Time | 25s |
| Jam Duration | How long the info system blackout lasts | Time | 15s |
| Initial Jam Charges | Charges available at start | Number | 3 |
| Simple Mode Jam Only | Disable admin/cams remote access (jamming only) | Toggle | False |
| Move With Device | Allow player movement while using hacker device | Toggle | True |
| Max Battery Seconds | Maximum battery lifespan of hacker device | Time | 10s |
| Battery Per Download Second | Rate of battery drain when downloading info | Time | 2s |
| Download Range | Distance required to download info | Multiplier | 1.0x |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Injector_Role_Icon.png" />Injector
#### **Impostor Support**

The Injector injects targets with random negative or positive status effects, disrupting their controls, speed, or vision.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Injection Cooldown | Cooldown between injections | Time | 25s |
| Shared Cooldown | Shares cooldown with standard kill button | Toggle | True |
| Effect Delay | Delay before injected chemicals take effect | Time | 5s |
| Effect Duration | Duration of the positive or negative boost | Time | 45s |
| Initial Uses | Darts Injector starts with | Number | 4 |
| Double Injection Multiplier | Speed/effect multiplier when injecting same player twice | Multiplier | 2.0x |
| Positive Effects Enabled | Allow injector to roll positive boosts (speed, vision, etc.) | Toggle | True |

---

## Neutral Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Lawyer_Role_Icon.png" />Lawyer
#### **Neutral Benign**

The Lawyer is assigned a client (an Impostor or Neutral). The Lawyer wins if their client survives and wins the game. If the client gets voted out, the Lawyer loses. The Lawyer can use an **Objection** during meetings to clear votes from their client and force players to vote again.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Win Mode | How the Lawyer wins (Win with Client / Steal Win) | Enum | Win with Client |
| Objection Prevents Same Vote | Whether players are blocked from voting the same way after an objection | Toggle | True |
| Can See Client Role | Whether the Lawyer knows their client's exact role | Toggle | True |
| Die on Client Death | Whether the Lawyer perishes when their client dies | Toggle | True |
| Max Objections | Total objections allowed per game | Number | 1 |
| Max Objections Per Meeting | Limit of objections allowed in a single meeting | Number | 1 |
| Killer Client Chance | Probability of client being an Impostor/Killer | Percentage | 50% |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Shifter_Role_Icon.png" />Shifter
#### **Neutral Benign**

The Shifter starts without a role and must target a player during the round. At the next meeting, they steal the target's role. If the Shifter attempts to steal a non-Crewmate role (Impostor/Neutral), they commit suicide.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Shift Cooldown | Cooldown to target a player | Time | 25s |
| Can Shift Neutral Benign | Allow shifting with other Neutral Benign roles | Toggle | False |
| Shifted Player Becomes | Role assigned to the shifted victim | Enum | Crewmate |
| Steal Modifiers | Copy victim's modifiers in addition to their role | Toggle | False |
| Wins With Crew | Toggle if Shifter shares crewmate victory | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/BountyHunter_Role_Icon.png" />Bounty Hunter
#### **Neutral Evil**

The Bounty Hunter is assigned targets. The Bounty Hunter can only kill their assigned targets. They must eliminate all targets to win the game.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Kill Cooldown | Cooldown on the Hunt kill button | Time | 30s |
| Has Impostor Vision | Grants Impostor vision ranges to Bounty Hunter | Toggle | False |
| Can Kill In Round One | Allow targeting and killing in the first round | Toggle | True |
| Show Arrow | Display direction arrow pointing to the target | Toggle | True |
| Arrow Range | Tracking arrow range (Short/Medium/Long/Infinite) | Enum | Short |
| Targets to Kill | Total target eliminations required for victory | Number | 3 |
| Win Mode | Victory trigger configuration (Solo Win / Win with Winners) | Enum | Solo Win |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Pirate_Role_Icon.png" />Pirate
#### **Neutral Evil**

The Pirate challenges players to Rock-Paper-Scissors duels during meetings. Winning a configured number of duels wins them the game.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Duel Cooldown | Cooldown between starting Pirate duels | Time | 25s |
| Draw Counts As Win | Tie outcomes count as a Pirate victory | Toggle | True |
| Cant Duel Same Person Twice | Block Pirate from challenging the same player in consecutive meetings | Toggle | False |
| Win Mode | Victory condition alignment | Enum | Pirate Wins |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Pope_Role_Icon.png" />Pope
#### **Neutral Evil**

The Pope canonizes players to build their congregation. Once everyone is canonized, they trigger **Divine Judgement**, starting a countdown. If it reaches zero, everyone dies and the Pope wins.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Canonize Cooldown | Cooldown between canonizations | Time | 25s |
| Max Canonizations | Limit of players Pope can canonize | Number | 15 |
| Canonize Interactions | Enable target canonization through close proximity | Toggle | True |
| Judgement Duration | Duration of the Divine Judgement countdown | Time | 45s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Vulture_Icon.png" />Vulture
#### **Neutral Evil**

The Vulture must search for and consume dead bodies on the map. Consuming a set number of bodies wins the game.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Bodies to Eat | Required body consumption count | Number | 3 |
| Eat Cooldown | Cooldown between eating bodies | Time | 17.5s |
| Can Vent | Allow venting | Toggle | False |
| Scavenge Enabled | Enable arrow indicators pointing to dead bodies | Toggle | False |
| Scavenge Cooldown | Cooldown before using scavenge arrow | Time | 30s |
| Scavenge Duration | How long the scavenge tracking arrow remains visible | Time | 5s |
| On Lose Becomes | Backup role when win condition is impossible | Enum | Crewmate |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Doppelganger_Icon.png" />Doppelganger
#### **Neutral Killing**

The Doppelganger kills a player and instantly takes on their name, color, and cosmetics until the next meeting, leaving the body behind.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Kill Cooldown | Cooldown between kills | Time | 25s |
| Max Steals | Maximum appearance thefts allowed | Number | 0 (Unlimited) |
| Can Vent | Allow venting | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Pelican_Role_Icon.png" />Pelican
#### **Neutral Killing**

The Pelican swallows players whole to trap them in their stomach. Swallowed targets are digested when a meeting is called. If the Pelican dies, swallowed players are released safely.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Swallow Cooldown | Cooldown between swallowing targets | Time | 25s |
| Max Swallowed | Stomach capacity limit | Number | 3 |
| Can Use Map While Swallowed | Let swallowed victims view maps and minigames | Toggle | False |
| Can Swallow Through Shields | Allow swallowing to bypass Medic/Warden/Bodyguard shields | Toggle | False |
| Can Vent | Allow venting | Toggle | False |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/SerialKiller_Role_Icon.png" />Serial Killer
#### **Neutral Killing**

The Serial Killer must eliminate all other players to win alone. They can pull off vent kills, though this restricts their venting ability afterwards.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Can Report Bodies | Allow the Serial Killer to report corpses | Toggle | False |
| Maniac Mode | Increases SK speed when timer runs down | Toggle | True |
| Maniac Timer | Time limit before Maniac speed activates | Time | 45s |
| Maniac Cooldown | Reduced kill cooldown while in Maniac mode | Time | 20s |
| Kill Cooldown Reduction | Decreases cooldown after every successful kill | Toggle | False |
| Cooldown Reduction Per Kill | Cooldown time deducted per elimination | Time | 2.5s |
| Minimum Kill Cooldown | Hard lower limit for kill cooldown reductions | Time | 10s |
| Maniac Timer Reduction Enabled | Decreases Maniac timer duration per kill | Toggle | False |
| Maniac Timer Reduction | Time limit deducted per elimination | Time | 2.5s |
| Maniac Timer Limit | Hard lower limit for Maniac timer reductions | Time | 27.5s |
| Vent Kill Targets | Factions targetable from vents | Enum | Any |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Shroud_Role_Icon.png" />Shroud
#### **Neutral Killing**

The Shroud marks players with a trap. If another player interacts with the marked victim, they die. If no one interacts, the marked player dies when the meeting starts.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Kill Cooldown | Standard close-quarters kill cooldown | Time | 25s |
| Shroud Cooldown | Cooldown before placing another shroud trap | Time | 30s |
| Can Vent | Allow venting | Toggle | False |
| Shared Cooldown | Shroud and standard kill buttons share cooldown | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Arcanist_Role_Icon.png" />Arcanist
#### **Neutral Outlier**

The Arcanist draws Tarot cards from their deck, each with a unique effect that changes stats, gives Death Notes, changes roles, or triggers instant death.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Card Cooldown | Cooldown between card draws | Time | 30s |
| Deck Size | Total cards in the deck | Number | 10 |
| Allow Duplicate Roles | Allow duplicate roles from high priestess card | Toggle | False |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Jackal_Role_Icon.png" />Infiltrator
#### **Neutral Outlier**

The Infiltrator recruits two sidekicks from opposing teams. While recruits are alive, the Infiltrator is protected by a silent shield. The Infiltrator can only kill after all sidekicks have died. If the Infiltrator dies, all sidekicks perish via Lifelink.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Kill Cooldown | Cooldown for killing (unlocked after recruits die) | Time | 20s |
| Can Vent | Allow venting | Toggle | True |
| Shield While Sidekicks Alive | Protect Infiltrator with a shield while recruits survive | Toggle | True |
| Notify Sidekick Death | Alert Infiltrator when a recruited sidekick dies | Toggle | True |
| Lifelink Death | Recruits perish instantly when the Infiltrator dies | Toggle | True |

---

## Modifiers

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Child_Modifier_Icon.png" />Child
#### **Universal Modifier**

The Child is protected from being killed. They grow older every few seconds. Once they reach adulthood, they lose their protection.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Starting Age | Age the child starts at | Number | 5 |
| Adult Age | Target age to reach adulthood and lose protection | Number | 18 |
| Growth Interval | Seconds per age increase | Time | 30s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Clueless_Modifier_Icon.png" />Clueless
#### **Universal Modifier**

The Clueless modifier hides all task locations, task list indicators, and arrow guidance from the affected player.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Clueless Censor Type | Format of task text censorship (White Bars/Asterisks/Question Marks/Remove) | Enum | Asterisks |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Death_Note_Icon.png" />Death Note
#### **Neutral Killing Modifier**

Grants the ability to write a custom Death Note that is displayed to all players when the victim's body is reported.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Death Note Timer | Duration target has before suffering heart attack | Time | 40s |
| Death Note Max Uses | Total death note notebook uses | Number | 1 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Drunk_Modifier_Icon.png" />Drunk
#### **Universal Modifier**

Distorts player movement controls, screen visibility, or speed, simulating a drunken state.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Drunk Duration | Number of meetings where movement controls are inverted | Number | 3 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Spiteful_Modifier_Icon.png" />Spiteful
#### **Universal Modifier**

Triggers negative status effects (blindness, slowness) on players who vote out the modifier owner during meetings.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Spiteful Impact | Strength of the debuff applied to voters | Percentage | 35% |
| Spiteful Effect Type | Buff type applied to voters (Lower Vision/Slowness/Increased Cooldowns) | Enum | Increased Cooldowns |
| Spiteful Duration Type | How long the voter debuff lasts (Next Rounds/Rest of Game) | Enum | Rest of Game |
| Spiteful Round Count | Duration in rounds (if next rounds duration type is chosen) | Number | 1 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Lucky_Modifier_Icon.png" />Lucky
#### **Impostor Modifier**

Randomizes the owner's kill cooldown between a set minimum and maximum range after each kill.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Min Kill Cooldown | Minimum cooldown boundary | Time | 10s |
| Max Kill Cooldown | Maximum cooldown boundary | Time | 50s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Venomous_Modifier_Icon.png" />Venomous
#### **Universal Modifier**

A modifier for Neutral Killing roles. When they eliminate a player, the body rots away, preventing reporting.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Time Before Body Rots Away | Delay before body disappears | Time | 5s |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/HekerB/TownOfUsMegaChujoweExtension/dev-v2/Images/Icons/Publicity_Modifier_Icon.png" />Publicity
#### **Crewmate Modifier**

Broadcasts the player's role or actions to the lobby feed, sacrificing anonymity for trust.

#### Game Options

| Name | Description | Type | Default |
| --- | --- | --- | --- |
| Publicity Amount | How many Publicity modifiers can be assigned | Number | 0 (None) |
