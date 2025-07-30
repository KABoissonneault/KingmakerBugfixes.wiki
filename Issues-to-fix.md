This page lists some issues that have been investigated, or at least reported. Contributors are free to grab any of these and submit a pull request.

Do not report any issues already listed on the Pathfinder Kingmaker fandom wiki. These are already known and monitored. The list of these issues can be found here: https://pathfinderkingmaker.fandom.com/wiki/Category:Articles_Listing_Bugs_in_Kingmaker

Consider checking Issues with the tag "KM issue": https://github.com/KABoissonneault/KingmakerBugfixes/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22KM%20issue%22

# Found Issues

These issues have been observed and are not documented above, but still need investigation.

* Double weapon second head name: When using a double weapon with a unique name (ex: Datura), the second name will show a generic weapon name in combat logs and overtips
* Weather effects don't apply Perception penalty

# Investigated Issues

These are some issues that have been investigated and have a known solution, but no efforts have been done to fix or test them yet.

### Spells and Buffs

* Web Spell: Spell school should be Conjuration instead of Transmutation
  * Be sure to change Thassilonian mage spell lists
  * Because this affects Octavia significantly early, please use a setting to allow turning off the fix
* Magical Vestment: Armor/Shield enhancer should be on the item instead of character, and shouldn't stack with other sources of armor
  * Current solution gives Armor Enhancement / Shield Enhancement AC to the character, which erroneously stacks with Mage Armor and Braces of Armor (which give normal Armor AC)
  * Magical Vestment, Armor is supposed to work without armor - it should just give you Armor AC equal to the bonus of the spell. Because of this, we can't just make the spell apply an item enchantment, it needs to work even without an item in the slot
  * An idea would be to check the Armor AC of the body slot, and make Magical Vestment give Armor AC equal to current body slot + spell enhancement. If the body slot changes, remove the buff
* Explosion Ring: does not give +12 damage bonus to Bombs
  * RingofBigBoomFeature (9583bd98ef0b65a448ac79c5ec273db8) uses a `AddInitiatorAttackWithWeaponTrigger` component, which triggers on weapon attacks, but most bombs are abilities
  * There are no known buffs that add damage bonus directly, but the Acerbic Ring adds Alchemist Bomb ranks and caster levels for an extra 1d6
* Swarms: "Distraction" nausea does not have a Nauseated descriptor, and does not apply save bonuses from Remove Sickness
  * The distraction is done as a simple context-free saving throw
  * WotR redid swarm mechanics entirely. Could be ported to KM maybe
* Flying: missing on some spells, does not protect against damage (Deadly Earth, Obsidian Flow), does not make immune to trip
  * CotW fixes most of this: https://github.com/Holic75/KingmakerRebalance/blob/87b4ca0d486b58b7b4b30d2f7704fbe59fec5565/CallOfTheWild/MechanicsFixes/FixFlying.cs
  * Still missing Deadly Earth handling. Also, Deadly Earth needs Ground descriptor

## Kingdom and World

* Story Travel Encounters fail on Upgrade Regions: Can miss events (ex: Sharel's "A Bloody Craft" or "Honor and Duty" quest) because all the regions are upgraded
  * RandomEncounterControll.RollTravelEncounter checks for GlobalMapEncounterChance on all encounters. Can check if blueprintRandomEncounter avoid type is "Disabled" or "AtWill", and ignore GlobalMapEncounterChance if so.
* Assassin's Guild: Building Blueprint (449a534c27f58ad47b36a32517f99bb5) checks four alignment restrictions
  * Could probably be changed in code to one restriction that checks for `TrueNeutral | NeutralEvil | ChaoticNeutral | ChaoticEvil` as a single flag
* Thieves Guild: same alignment restrictions problem as Assassins Guild
* Black Market: can be built without a Thieves Guild, on any alignment
  * Needs the same alignment restriction fix as above
  * Needs `OtherBuildingRestriction` for Thieves Guild
* ShrikeHills_Upgrade_ItsaMagicalPlace (f9e28dd6f77a0b5468b2325b91c4195c) does not grant ItsaMagicalPlaceKingdomBuff
  * See ShrikeHills_Upgrade_Fortress for reference where to put it (in the EventFinalResults component's first EventResult's actions).
* SouthNarlmarches_Upgrade_ResearchofTheCandlemere: Buff gives +18 globally instead of +3 in adjacent regions
  * In components for buff application, CopyToAdjacentRegions should be false false
  * In CandlemereTowerResearchKingdomBuff, OnlyInRegion should be true, and IncludeAdjacent should be true
* ErastilHolyPlaceKingdomBuff: +5 sacred Lore (Nature) bonus does not work
  * Should be using `BuffSkillBonus`, like PathfinderLodgeBuff (b6c1e88b214a3e7439d3df6f1e35465c)
* Embassy Row provides +3 to Grand Diplomat rolls across the whole barony/kingdom, not just local region. And only to Problems.
  * OnlyInRegion:true, ApplyToOpportunities:true (uses "situations" in description)
* StaRank10-WigmoldSystem: ApplyToOpportunities:true (uses "situations" in description)
* RankUp_Population_3 — could use an icon, name and description.

## Dialogue and Script

* Candlemere Tower: "Delaying the fight with Duke Dazzleflare prevents you from getting "The Magic of Candlemere Tower" region upgrade"
  * Cue f099ec070656d0f45981e29aeac9d190 (start fight cue) needs the same unlock flag component from Cue 6cb8e41da2008be4d999124fb86a8270 (Cue_CNDLMR_BossOk)
  * Putting it in Cue `bb7604aa9e074ec40974a5ae9973e5fd` "Cue_CNDLMR_BossWait" would probably make it too exploitable
* Unrest in the Streets: First citizen check has bad DCs for -2, -3, and -4
  * In Cue `f0a74d43a46cff44e9cefa07710bb1e6` "Check_0039" (Diplomacy) and `46b410623d176764fbd57bdc0e5b921d` "Check_0100" (Intimidate), the DCModifiers have 6 modifiers goin from "angry mob" score of 3 and down. But after -1, you have no modifiers (hence why -2 and -3 are harder than -1), and -4 has three modifiers for a total of -45

## Won't Fix (Probably)

Issues that are held back by Kingmaker architecture limitations, and not simple mistakes. No sense requesting those, they require too much work, and the final result would be a big mod compatibility issue. Programmers are free to investigate alternative solutions if they can find one.

### Rulebook Events don't track stat descriptors

This category of issue is related to the fact that for "conditional" modifiers, like Bracers of Archery adding damage if the user is attacking with a bow, the bonuses are evaluated at the time of the ruling being invoked. The whole `RulebookEvent` system only uses simple integers, not a `ModifiableValue` like in Wrath of the Righteous. This means that descriptors like "Competence" or "Morale" are entirely lost from the process, and we don't have the information required whether the current attack bonus has any existing "Competence" bonus.

* Bracers of Archery: bonus is untyped, not Competence

### Fact Components have no data serialization

When a buff is added to a unit, the actual effects are determined by components. These components modify the unit's statistics and other attributes when turned on, and remove them when turned off. When you save the game, everything is turned off and back on again, but no data is lost, so it's easy to restore the buff to what it was before saving. But when loading a save, the data is entirely wiped and recreated from the contents of the save file. This means that everything that is not on the save file is lost.

Wrath of the Righteous has proper support for this, but not Kingmaker

* Feral Mutagen: Uses `EmptyHandWeaponOverride` fact component to apply claws, claws are recreated from scratch on reload, all buffs are lost

### Buffs that have an effect on expiration also trigger on zone transitions

Some buffs use an `AddFactContextActions` component to trigger actions when activated or deactivated. The issue is the deactivation occurs on zone transitions, save, and load. The system has no way to distinguish between losing a buff because it's expired, or losing a buff because something wants to recalculate.

WotR fixes this by having a new Dispose event, which triggers actions when the buff truly expires. But this relies on a special component runtime system that Kingmaker does not have.

* Cognatogen damage triggers on every zone transition while in the Capital
  * This issue used to persist to WotR before they moved to the Dispose event
  * Other zone transitions don't seem to be an issue. Maybe units are untargetable in non-capital transitions?

# References

There are some Kingmaker mods that have fixed issues before, but are no longer maintained, and aren't necessarily used by all users for many reasons.

* Call of the Wild: https://github.com/Holic75/KingmakerRebalance

Many issues also exist in Wrath of the Righteous, and have been fixed by mods there. Be sure to check with the author before copying code over.

* Tabletop Tweaks - Base (Vek17 approved porting fixes): https://github.com/Vek17/TabletopTweaks-Base
* Wrath Patches : https://github.com/microsoftenator2022/WrathPatches