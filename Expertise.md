To assign Expertise to a skill:

Add Tags.
Group Id: ProfDouble
TagId: SkillName
Name: Name of skill
Abbrev: Name of skill

Add Eval Script.
Phase: First 
Priority: 1000

Script:

      ~if we've been disabled, get out now
      doneif (tagis[Helper.Disable] <> 0)

      ~assign our expertise to the hero
      perform hero.pushtags[ProfDouble.?]