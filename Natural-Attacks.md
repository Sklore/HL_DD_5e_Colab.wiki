### Fields to manipulate on Other melee natural and Other ranged natural

* livename  <- gives the Melee or Ranged attack a name
* sbName <- gives the attack a shortblock name
* wReach <- The reach of a melee weapon
* wDieCount <- The number of dice to roll
* wDieSize <- The size of the dice
* wDamExtra <- any extra damage caused, this is put in after the word damage and then is padded at the end with the word damage.
* wDamTypeOvr <- Overrides base damage type
* wRangeNorm <- numerical value of short range
* wRangeLong <- numerical value of long range
* wAttackEff <- Additional text field after the " damage." added to the end of the Hit: string. 
* wDCntVers <- Number of dice when using a versatile attack with two hands (see Versatile property tag)
* wDSizVers <- Type of dice when using a versatile attack with two hands (see Versatile property tag)
* wTarget <- The text for the attack’s target. “One Target” or “Two Tiny Creatures,” etc.

Example: 

`
<bootstrap thing="wOtherMel">
      <autotag group="AttackTarg" tag="1Target"/>
      <autotag group="DamTypeOvr" tag="dtBludgeon"/>
      <assignval field="wDieCount" value="4"/>
      <assignval field="wDieSize" value="6"/>
      <assignval field="wReach" value="5"/>
      <assignval field="wDamExtra" value=" plus 7 (2d6) fire and 7 (2d6) piercing "/>
     <assignval field="livename" value="Fireshield"/>
      <assignval field="sbName" value="Fireshield"/>
</bootstrap>
`

Fireshield. Melee Weapon Attack: +0 to hit,reach 5 ft., one target. Hit: 14 (4d6) bludgeoning plus 7 (2d6) fire and 7 (2d6) piercing damage. 

### Tags to manipulate on Other melee natural and Other ranged natural

* wProperty.Spell   <- changes the attack from a weapon to a spell attack
* wProperty.Finesse  <- adds the calculation to allow DEX or STR bonuses
* wProperty.Versatile <- increases damage dice and/or number when used with two hands. See those fields above
* DamageOpt.aDEX <- forces attack to choose between STR or DEX, whichever is higher for damage only
* DamageOver.aWIS <- overrides the damage attribute (in this case with WIS)
* MelAttOver.aWIS <- overrrides the attribute that calculates melee attack bonus (WIS here)
* RanAttOver.aWIS <- changes the attribute for ranged attack bonuses
* MelAttOpt.XXXX <- use the attribute as an optional attack bonus (whichever is higher)
* RanAttOpt.XXXX <- use the attribute as an optional attack bonus (whichever is higher) 

XXX in the cases above are either aSTR, aDEX, aCON, aINT, aWIS, and aCHA




