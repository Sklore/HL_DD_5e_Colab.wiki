Make the spells tab appear:

- perform hero.assign[Hero.Caster]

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
