#Setting the Focus

You can use the "setfocus" command to effectively "bookmark" a certain context, from which you can then begin any transition by using the command "focus". This can be quite a timesaver over repeatedly transitioning to the same place many times in the same script, as seen in our example code in Tutorial 6, and can make scripts easier to read if you need to make the same change to one of many possible choices.

The focus is local to each eval script, and does not "carry over" to later eval scripts. You can tell if a focus has been set using the "state.isfocus" target, which evaluates to 1 if a focus has already been established, and 0 otherwise. (A focus might fail to be set, for example, if the pick you transitioned to is not present on the hero.) Here's an example of the focus in use:

    ~set the focus to a different ability score based on a tag
    if (tagis[Affects.Strength] <> 0) then
      perform hero.childfound[aSTR].setfocus
    elseif (tagis[Affects.Dexterity] <> 0) then
      perform hero.childfound[aDEX].setfocus
    elseif (tagis[Affects.Constitution] <> 0) then
      perform hero.childfound[aCON].setfocus
      endif

    ~if we didn't choose an ability score, we can't go any further
    doneif (state.isfocus = 0)

    ~add a bonus to whatever ability score we picked
    focus.field[Bonus].value += 2
  
You can also "perform state.clearfocus" to remove an existing focus, but this is usually not necessary, as establishing a new focus while one exists merely overwrites the previous focus.