This page lists some issues that have been investigated, or at least reported. Contributors are free to grab any of these and submit a pull request.

Do not report any issues already listed on the Pathfinder Kingmaker fandom wiki. These are already known and monitored. The list of these issues can be found here: https://pathfinderkingmaker.fandom.com/wiki/Category:Articles_Listing_Bugs_in_Kingmaker

Consider checking Issues with the tag "KM issue": https://github.com/KABoissonneault/KingmakerBugfixes/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22KM%20issue%22

# Known wiki issues

Excludes issues that are fixed or described in the sections below

## Abilities & Items
* https://pathfinderkingmaker.fandom.com/wiki/Artifice_Domain
* https://pathfinderkingmaker.fandom.com/wiki/Bashing_Shield/Shield_Bash
* https://pathfinderkingmaker.fandom.com/wiki/Black_Salt
* https://pathfinderkingmaker.fandom.com/wiki/Bloodthirst
* https://pathfinderkingmaker.fandom.com/wiki/Breath_of_Life (RestoreHealth descriptor)
* https://pathfinderkingmaker.fandom.com/wiki/Colossal_Shade
* https://pathfinderkingmaker.fandom.com/wiki/Controlled_Fireball
* https://pathfinderkingmaker.fandom.com/wiki/Leopard_(Companion) (AnimalCompanionUpgradeLeopard stats)

## Quest
* https://pathfinderkingmaker.fandom.com/wiki/A_Broadsheet_from_New_Stetven
* https://pathfinderkingmaker.fandom.com/wiki/A_Letter_from_Lander_Lebeda 
* https://pathfinderkingmaker.fandom.com/wiki/A_Letter_from_Sarrona_Lebeda

# Found Issues

These issues have been observed and are not documented above, but still need investigation.

* Double weapon second head name: When using a double weapon with a unique name (ex: Datura), the second name will show a generic weapon name in combat logs and overtips
* Weather effects don't apply Perception penalty
* Toggle Abilities are annoying
  * Cannot be turned off when ran out of resources, meaning your next rest will probably start wasting Invisible Thief immediately, leaving you at 0 each time you need it
  * Many turn themselves on by default (ex: Combat Expertise), which gets reapplied on every save/load
  * Not sure DeactivateIfCombatEnded and DeactivateAfterFirstRound even work

# Investigated Issues

These are some issues that have been investigated and have a known solution, but no efforts have been done to fix or test them yet.

## Core

* Context Action Apply Saving Throw does not have descriptors, and does not apply saving throw bonuses
  * For example, Remove Sickness is meant to give +4 to saving throws against nauseated, but the saving throw from swarm distraction is done using a game action. This action has no context to what it relates to, so the SavingThrowBonusAgainstDescriptor component cannot know that Nauseated will be applied if the saving throw fails
  * WotR has some system where it fetches the nearest "Apply Buff" to get the buff's descriptors. Could do that, but might require a lot of patching around
  * Swarms: "Distraction" nausea does not have a Nauseated descriptor, and does not apply save bonuses from Remove Sickness
    * The distraction is done as a simple context-free saving throw

## Spells and Buffs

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
* Flying: missing on some spells, does not protect against damage (Deadly Earth, Obsidian Flow), does not make immune to trip
  * CotW fixes most of this: https://github.com/Holic75/KingmakerRebalance/blob/87b4ca0d486b58b7b4b30d2f7704fbe59fec5565/CallOfTheWild/MechanicsFixes/FixFlying.cs
  * Still missing Deadly Earth handling. Also, Deadly Earth needs Ground descriptor
* Crane Wing & Crane Riposte work regardless of free hand or not
  * Tough because KM always uses two hands, even with a 1h weapon and nothing in the other slot
  * Could still check only for 1h weapon + empty slot, even if it's still non-compliant
  * Adding a toggle for 1h/2h would be nice (especially for those who want the 1h animations), but maybe out-of-scope for bugfixes
* Baleful Gaze (and others) work even if the target is immune to gaze attacks
  * Immunity to Descriptor comes in two flavors: immunity to spells with descriptor, and immunity to buffs with descriptors
  * Baleful Gaze is neither, it's an area of effect that damages stats directly
  * Each such ability probably needs to be handled to check for Gaze Attack immunity manually in the ability itself
* Aura of Faith: does not apply the "Good" alignment on attacks other than the Paladin on enemies
  * Similar to the Alkali Gloves, the `AddIncomingDamageWeaponProperty` component used by this aura is calculated as part of `RuleCalculateDamage` in KM, while it's `RulePrepareDamage` in WotR (earlier)
  * So the damage probably comes too late to be detected by `AddDamageResistancePhysical`. Probably needs to be replaced by a new component

## Items

* https://pathfinderkingmaker.fandom.com/wiki/Alkali_Gloves
  * The `AdditionalDamageOnHit` component used by the gloves is calculated as part of `RuleCalculateDamage` in KM, while it's `RulePrepareDamage` in WotR (earlier)
  * The `AddEnergyImmunity` component used by units like Illthuliak is also part of `RuleCalculateDamage`, which only accounts for the current damage bundles
  * So the damage probably comes too late to be made immunized. Probably needs to be replaced by a new component
* Helmet of the Guiding Light needs rest to get abilities
  * It's a single ability, it should just work

## Kingdom and World

* Advisor rank up throne room events all give a hidden `RankUp_` Kingdom Buff, where some of them are used only to querry in other places, but some of them give invisible bonuses
  * RankUp_Population_3: gives +1 to resolving problems, like ComRank3-EasierProblems (Heeding the Poor and Weak), but this one is invisible
  * RankUp_Espionage_3: gives +1 Espionage on Fail (not disaster), like EspRank3-GrowthonFailures (Loyal Spies), but this one is invisible 
  * It's like for these few, they move the buff to a project, then forgot to remove it here
  * We could either make rankup bonuses visible, or remove them (and potentially compensate by buffing the project version)
* Building upgrades don't check building requirements other than city size
  * Dwarven Bastion should require researching either Restoration of Bronzeshield Fortress or Silvershield Fortress, but can instead be upgraded from Reinforced Walls immediately upon having a City
  * Probably should call `building.CheckRestrictions(this)` in `SettlementState.CanBuildUprgade`

## Stability and Visuals

* Dynamic World Map Markers (ex: settlements, little flag on claimed resources) don't get cleared when you load to another save. They will disappear when you reboot the game

## Dialogue and Script

## Won't Fix (Probably)

Issues that are held back by Kingmaker architecture limitations, and not simple mistakes. No sense requesting those, they require too much work, and the final result would be a big mod compatibility issue. Programmers are free to investigate alternative solutions if they can find one.

### Rulebook Events don't track stat descriptors

This category of issue is related to the fact that for "conditional" modifiers, like Bracers of Archery adding damage if the user is attacking with a bow, the bonuses are evaluated at the time of the ruling being invoked. The whole `RulebookEvent` system only uses simple integers, not a `ModifiableValue` like in Wrath of the Righteous. This means that descriptors like "Competence" or "Morale" are entirely lost from the process, and we don't have the information required whether the current attack bonus has any existing "Competence" bonus.

Compare `EquipmentWeaponTypeEnhancement` for example.

* Bracers of Archery: bonus is untyped, not Competence
* Challenge Evil: bonus is untyped
* Manticore's Claw: natural attack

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

### Some items that give abilities require resting with the item to get them

Those items do not use the normal "Ability" system that items have. Instead, it's handled through game actions, which don't work the same way. Fixing these seems a bit of a mess to make it consistent with the normal item abilities

* Ovinrbaane
* Trailblazer's Helm
* Charon's Touch

# References

There are some Kingmaker mods that have fixed issues before, but are no longer maintained, and aren't necessarily used by all users for many reasons.

* Call of the Wild: https://github.com/Holic75/KingmakerRebalance

Many issues also exist in Wrath of the Righteous, and have been fixed by mods there. Be sure to check with the author before copying code over.

* Tabletop Tweaks - Base (Vek17 approved porting fixes): https://github.com/Vek17/TabletopTweaks-Base
* Wrath Patches : https://github.com/microsoftenator2022/WrathPatches