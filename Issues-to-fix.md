This page lists some issues that have been investigated, or at least reported. Contributors are free to grab any of these and submit a pull request.

# Issues

Do not report any issues already listed on the Pathfinder Kingmaker fandom wiki. These are already known and monitored. The list of these issues can be found here: https://pathfinderkingmaker.fandom.com/wiki/Category:Articles_Listing_Bugs_in_Kingmaker

Consider checking Issues with the tag "KM issue": https://github.com/KABoissonneault/KingmakerBugfixes/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22KM%20issue%22

## Found Issues

* Double weapon second head name: When using a double weapon with a unique name (ex: Datura), the second name will show a generic weapon name in combat logs and overtips
* Weather effects don't apply Perception penalty

## Investigated Issues

These are some issues that have been investigated and have a known solution, but no efforts have been done to fix or test them yet.

* Web Spell: Spell school should be Conjuration instead of Transmutation
  * Be sure to change Thassilonian mage spell lists
  * Because this affects Octavia significantly early, please use a setting to allow turning off the fix
* Magical Vestment: Armor/Shield enhancer should be on the item instead of character, and shouldn't stack with other sources of armor
  * Current solution gives Armor Enhancement / Shield Enhancement AC to the character, which erroneously stacks with Mage Armor and Braces of Armor (which give normal Armor AC)
  * Magical Vestment, Armor is supposed to work without armor - it should just give you Armor AC equal to the bonus of the spell. Because of this, we can't just make the spell apply an item enchantment, it needs to work even without an item in the slot
  * An idea would be to check the Armor AC of the body slot, and make Magical Vestment give Armor AC equal to current body slot + spell enhancement. If the body slot changes, remove the buff
* Feral Mutagen: Loses enchantments when loading save
  * Feral Mutagen applies claws when the component of the buff is turned on, and removes them when turned off. The claws used by this buff are not saved in the save file, and therefore cannot be restored on save load. Wrath of the Righteous correctly saves these, but it requires a whole new system for having save data in action components, which Kingmaker does not have
* Inherent Bonuses don't work (ex: Okbo's "EkunWolfDefensiveFeature")
  * Wrath of the Righteous count Inherent bonuses as similar to Racial bonuses (ex: Permanent Value, , and apply in all the same places. Kingmaker simply does not consider them at all
* Temple of Abadar: Divine 7 Rank-up event fails when trying to pick this option
  * Seems to be missing from KingdomRoot (cdba36795a8ae944091f4b9f94e6d689)
* Story Travel Encounters fail on Upgrade Regions: Can miss events (ex: Sharel's Honor and Duty quest) because all the regions are upgraded
  * RandomEncounterControll.RollTravelEncounter checks for GlobalMapEncounterChance on all encounters. Can check if blueprintRandomEncounter avoid type is "Disabled" or "AtWill", and ignore GlobalMapEncounterChance if so.
* Assassin's Guild: Building Blueprint (449a534c27f58ad47b36a32517f99bb5) checks four alignment restrictions
  * Could probably be changed in code to one restriction that checks for `TrueNeutral | NeutralEvil | ChaoticNeutral | ChaoticEvil` as a single flag
* Raise Dead does not give 2 negative levels
  * Wrath of the Righteous implements this in the Blueprint (a0fc99f0933d01643b2b8fe570caa4c5), and locks behind "Enemy Stats Adjustment >= Normal". KM has everything to implement this too
  * Lock this fix behind an opt-out setting

## Wrath of the Righteous issues

Many issues also exist in Wrath of the Righteous, and have been fixed by mods there. Be sure to check with the author before copying code over

Here are some references:

* Tabletop Tweaks - Base (Vek17 approved porting fixes): https://github.com/Vek17/TabletopTweaks-Base