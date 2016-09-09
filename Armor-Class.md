#Armor Class

Armor Class information is held in the ArmorClass pick. This pick includes Modifiers (see above). The following fields are available:

tAC - Armor Class.
tACArmor - Armor bonus from Armor.
tACShield - Armor bonus from Shields.
tACDexMod - Armor bonus from your Dexterity attribute bonus.
tACNatural - Natural armor bonus.
tACMisc - Armor bonus from miscellaneous sources (see Modifiers section for details).

## Timing

For modifications to have any effect on other fields (e.g., changes to the base attack bonus affecting the melee and ranged attack bonuses), any priority before the "Final" phase should be used. The final values are available in the "UserFinal" or later phases.

## Examples

<eval value="1" phase="UserPreAt" priority="10000"><![CDATA[

~ Add a +2 Morale Bonus to our armor class
hero.child[ArmorClass].field[BonMorale].value = maximum(hero.child[ArmorClass].field[BonMorale].value, 2)

~ Add a +5 dodge bonus to our armor class
hero.child[ArmorClass].field[tACDodge].value = hero.child[ArmorClass].field[tACDodge].value + 5

]]></eval>

## How to add bonus to AC

hero.childfound[ArmorClass].field[Bonus].value += X