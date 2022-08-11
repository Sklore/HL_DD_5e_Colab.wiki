Make the spells tab appear:

- perform hero.assign[Hero.Caster]


***



**Class Tags - Spell List offered**

sClass cHelpXXX <- where XXX is the abbreviation for the class that owns the spell list
* cHelpBrd <- Bard
* cHelpClr <- Cleric
* cHelpDrd <- Druid
* cHelpPal <- Paladin
* cHelpSor <- Sorcerer
* cHelpWiz <- Wizard
* cHelpWlk <- Warlock

**Spell Tags - Type of Spell**

* Helper SpellLike
* Helper Memorized
* Helper NeedAttune
* Helper EquipAvail
* Helper RaceSpell
* Helper RitualSpel
* Helper ItemSpell

**Spell Tags - Usage Types**

* Usage AtWill
* Usage Day
* Usage LongRest
* Usage ShortRest
* Usage Charges
* Usage Constant
* Usage Active
* Usage Hour

Innate Spellcasting - Self Only
Fields:
Field Id: sNameMod
Value: self only > Assign


***


**Give a race access to a Spell without scripting**

Sometimes you use the spellcasting helper to create a spellcaster and give it a spell not in the normal spell list. Like warlock doesn't have Scorching Ray in its spell list you can:

In Tags of Base Race:

Group ID: ClsAllowSp

TagID: (spell ID, like spScorRay)

Name: Leave blank

Abbrev: Leave blank

**Quick way to give a race the correct casting slots without scripting**

In Tags of Base Race:

Group ID: Helper

TagID: (base caster type = WarlocCast, FullCaster, HalfCaster, or 3rdCaster)

Name: Leave Blank

Abbrev: Leave Blank 

**Overwrite spell name**

Example: Innate casting for yuan-ti has an at will animal friendship (snakes only). 

for it to show correct in the spells tab open the bootstrap for animal friendship

Give it a field with the properties

Field ID: sNameOver

Value: Animal Friendship (Snakes Only)

This updates the spell name on the appropriate tabs and not just on output. 

****Inside a script call**** for a special ability, like Eldritch Blast modifiers:

Set at Render 10000

~ Change Eldritch Blast

foreach pick in hero from BaseSpell where "thingid.spEldrBlas"

  eachpick.field[livename].text = "Eldritch Blast (range 300 ft., +3 bonus to each damage roll)"

  eachpick.field[sbName].text = "eldritch blast (range 300 ft., +3 bonus to each damage roll)"

nexteach


***


**Spells that are per long rest & Spell Slots**

A lot of newer features grant spells to the hero that are #/long rest, but can also be cast with any available spell slots. We have a new procedure to support this. See the Custom Ability c5CDGfPsiRch as an example for how to handle this. 

Bootstrap the spell twice. The first time should be with field TrkMax = # and tags Helper.SpellLike and Usage.LongRest (or whatever usage, like Short Rest, Day, etc. the spell is available). Then on the second bootstrapped version, add 
tags Helper.Free, Helper.Memorized, Hide.Spell, and Custom.OnlyIfCaster**X**, with X being the level of the spell. 

On the feature that's granting these spells, add the same numbered Custom.OnlyIfCasterX tag as well. Then in its eval scripts, around timing Final 10000, simply add "call 5CShowSpls". That calls the new Procedure, which will do all the lifting of testing for the apporpriate spell slot levels. Once if finds what level spell slots you have, it will remove the Hide.Spell tag from the 2nd bootstrap, allowing it to show up on the heroes list of spell-slot castable spells. Voila!


***


**Spellcasting as an Action**

* x5CSpellCast - Standard spellcasting, with At Will, 1/day, etc.
* x5CSplCstMa - Same as above, but will not include the text saying the caster needs no material components.
* x5CSpellPSi - Psionics spellcasting, such as the gem dragons.

When programming spellcasting for named NPC's, just add the field "abText" to whichever of these two spellcasting abilities you've chosen, and put the proper name in that field.

By default, the abilities will read "The (full name of the monster) casts these spells..." When you use the abText field, it'll instead read "(abText) casts these spells..." This will significantly reduce the need to change the header, something that's been a pain point in the past.

Other than these changes, you'll want to pick the casting attribute and add the individual spells on the race, like you would for innate spellcasting. Now it'll all show up on the monster as an action, complete with the spell save DC, spell attack, etc. text if the chosen spells need those.