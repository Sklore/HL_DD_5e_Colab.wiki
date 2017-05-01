There are two ways to do this, at it depends on the base class on which way you go. If the base class has a Spellcasting attribute set, then the standard way will work

    perform linkage[table].setfocus
    doneif (state.isfocus = 0)
    
    doneif (tagis[Helper.Disable] <> 0)
    
    ~ Spellcasting attribute
    perform focus.setlinkage[castattr,BaseAttr,"IsAttr.aWIS"]
    
    ~ Spellcasting type
    perform focus.assign[CasterType.SpontKnow]
    perform focus.assign[CasterSrc.Divine]
    perform focus.assign[Helper.WarlocCast]
    perform focus.assign[sClass.cHelpMnk]
    
    ~ Cantrip Array
    focus.field[cArrKnCan].arrayvalue[3] += 1
    focus.field[cArrKnCan].arrayvalue[6] += 2
    focus.field[cArrKnCan].arrayvalue[11] += 3 
    focus.field[cArrKnCan].arrayvalue[17] += 4`

However, if it does not have a spellcasting attribute set you need to alter one line

    ~ Spellcasting attribute
    perform focus.setlinkage[castattr,BaseAttr,"IsAttr.aWIS"]

Needs to become

    ~ Spellcasting attribute
    perform hero.childfound[cHelpMnk].assign[SplAttr.aWIS]