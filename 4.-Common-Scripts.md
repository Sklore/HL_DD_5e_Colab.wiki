Collecting useful Scripts

**Attribute is greater or equal to:**

Expr-reqs > Requires minimum 13 Dexterity. 
* #attrvalue[aSTR] >= X
* #attrvalue[aDEX] >= X
* #attrvalue[aCON] >= X
* #attrvalue[aINT] >= X
* #attrvalue[aWIS] >= X
* #attrvalue[aCHA] >= X

**Can cast spell?** Pre-req
* ~ Test that the character has at least one spell
* ~ or spell-like ability. &
* var HasSpells as number
* Call 5CHasSpell
* @valid = HasSpells

Does this allow checking of spell levels?

**Proficient with armor?** Expr-reqs
* Requires proficiency with Medium Armor. 
* tagis[ArmProfGrp.ArmorLight] <> 0
* tagis[ArmProfGrp.ArmorMed] <> 0
* tagis[ArmProfGrp.ArmorHeavy] <> 0
* Shields?

**Proficient with skill?**
* ?

**Proficient with tool?**
* ?

**Add a text to all melee weapon**

postlevels 10000

    ~ If we're disabled, do nothing
    doneif (tagis[Helper.Disable] <> 0)
    foreach pick in hero from BaseWep where "wCategory.Melee"
       #extradamage[eachpick, " damage plus 10 (3d6) poison", field[thingname].text]
    nexteach	