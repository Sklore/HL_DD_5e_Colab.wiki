#Important Eval Script Concept: Conditionals (if/then Statements)

Conditional statements control which "section" of code runs under certain circumstances, like a requirement that you be at least level 3 before you gain some benefit. If the expression within the parentheses is true, then that branch of the conditional statement is entered and the code within the branch is carried out. The general format of an "if" statement is:

    if (left side relationship right side) then
      ~do stuff
      endif
  
Common relationships are:

>= means "is the left side greater than or equal to the right side?"
> means "is the left side greater than the right side?"
<= means "is the left side less than or equal to the right side?"
< means "is the left side less than the right side?"
= means "are both sides equal?"
<> means "are both sides NOT equal>"
Conditional statements can have multiple branches (those after the first are preceded by "elseif"), and once one of the branches is found to be true, all subsequent branches are ignored. This allows you to set up hierarchies based on the order you place the statements. For example:

    if (field[xAllLev].value >= 10) then
      ~do stuff A
    elseif (field[xAllLev].value >= 5) then
      ~do stuff B
      endif
  
As stated above, ">=" means the left side is greater than or equal to the right side, so if the xAllLev field value is 10 or higher, "stuff A" will run, if it is between 5 and 9 "stuff B" will run, and if it meets neither condition then no code is run at all!

Finally, as the last branch in a conditional statement, you can add a default set of code to run if all other branches fail. This default branch is preceded by "else", like so:

    if (field[xAllLev].value >= 10) then
      ~do stuff A
    elseif (field[xAllLev].value >= 5) then
      ~do stuff B
    else
      ~do stuff C
      endif
  
For more information on if statements, check out our Authoring Kit Wiki.