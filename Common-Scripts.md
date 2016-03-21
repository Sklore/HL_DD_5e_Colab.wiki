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

**Proficient with armor?** Expr-reqs
* tagis[ArmProfGrp.ArmorLight] <> 0
* tagis[ArmProfGrp.ArmorMed] <> 0
* tagis[ArmProfGrp.ArmorHeavy] <> 0

**Proficient with skill?**
* #hasfeat[fSkillFoc] <> 0 - NOPE

**Proficient with tool?**