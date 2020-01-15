This page contains all the collected tutorial information for entering monsters into Hero Labs. It is aimed at people who have zero coding experience but want to help out. At the moment, this guide is specifically written with Mordekainens Tome of Beasts in mind but when we start working on the next project I will update the information below where it is required.

The original post can be found here: http://forums.wolflair.com/showthread.php?t=60965

## **First step: Preparation**

How to update to the latest Community Pack Build
1. Sign up for a [Github](https://github.com/) Account. This is a necessary step because this is where we work. 
2. [Download](https://github.com/Sklore/HL_DD_5e_Colab/archive/master.zip) the latest build of the Community Pack from the Github.
2. Open Hero Lab and go: Tools > Explore Folders > Game System Data Folder
3. This will open a folder and in here you need to put all the files that were in the download above (when you update the community pack from within Hero Lab all that is really happening is the latest version of the files are being put into this folder).
4. Restart Hero Lab. You now have the latest unreleased version of the Community Pack installed. 

**Familiarise yourself with Github**
1. Head back to GitHub and have a look at [our site](https://github.com/Sklore/HL_DD_5e_Colab).
2. Go into Issues > [Official Mordenkainen's Tome of Foes Ticket](https://github.com/Sklore/HL_DD_5e_Colab/issues/834).
3. This is where we are discuss our progress on this book. 
4. For MTOF, also check the [tracking board](https://github.com/Sklore/HL_DD_5e_Colab/projects/3?add_cards_query=is%3Aopen). Currently, we are working by the letter, so choose a letter that's not already being worked on and update the tracking board and set it as 'in progress'. 
5. Open Hero Lab
6. Enabled Data File Debugging (Develop > Enable Data File Debugging) (This just enables more advanced features. You can right click on things within Hero Lab to find out that things name for example, a feature that you will use later)
7. Open the Hero Lab Editor (Tools > Show Editor)
8. Open the MTOF file (File > Open Data File > C:\ProgramData\Hero Lab\data\5e > COM_5ePack_MTOF - Monsters.User)
9. This opens all the Monsters in the Editor. You will save your work in this local file.

You are now ready to begin.

## **Second step: Entering Monsters in Hero Lab**

1. Click Race > Race to see a list of all the monsters. 

![](https://i.imgur.com/DU6sfL3.png)

2. Note that the majority of the work is complete. We still need to add all special abilities, actions, reactions, lair actions. They are not configured in the same 'thing' as a monster but made as new 'things' and linked back to the monster 'thing'. Yes 'thing' is a technical term for an object within Hero Lab. Right now this means any special abilities but also natural attacks and stuff like legendary resistance etc. 
3. Pick the monster you want to do. 
4. Click on Race > Racial Special
5. This is where the special abilities are done. 
6. Check your monster stat block to see what needs to be added. If I'm doing the Adult Oblex for example all of these need to be made:
![](https://i.imgur.com/oJRfwrh.png)
7. You make these one at a time in the editor. 

## **Adding an ability**
1. Click bottom-left button "New (Blank)" so you can setup the new ability. 
2. In the Name you type the name. 
3. In the description you type the description.
3.a IMPORTANT: We do not include descriptive text. Only the mechanical elements of the description. We change the text by 10%.
4. You give it a unique ID. 
4.a **IMPORTANT** Please use the naming convention of ra5C<AbilityName>. This tells us that this thing belongs to the Community Pack. You can set the 5C bit to automatically appear by going Tools > Set User Identifier > 5C > Ok
Note: hero lab currently allows names up to 20 characters long but we have got wind that this will be changed back to 17. Therefore please limit your unique ids to 17 characters. 
5. Set the Feature Type per the stat block. This is a Special Ability in the stat block so I tick 'Special'.
6. Click Test Now.
7. Congratulations! You just made a Special Ability. 
8. You can make as many things as you like this way. They are not yet linked to the monsters. 
![](https://i.imgur.com/JikfPve.png)

## **Final Step: Adding your new ability to the monster profile**

So how do I link what I made to the monster?
1. Go back to the Monsters thing (Race > Race > Select Monster). 
2. Locate the Racial Special Abilities button and press that. It's about halfway down the monster screen.
3. Click "Click to Add Another Bootstrap".
4. A list will open. The abilities you've added earlier will be in the list. Search for the Special Ability you made and tick it. Remember to check the name. If you're working on MTOB the name convention will be "ra5C(abilityname)".
5. Press ok and ok again. 
6. Click Test Now. 

![](https://i.imgur.com/LIfFapV.png)

CONGRATULATIONS. YOU HAVE JUST ADDED A SPECIAL ABILITY TO A MONSTER!

You can test this by creating a new Portfolio in Hero Lab and adding an NPC to it. Select the monster from the Race list and inspect the Stat Block for the changes you have made. 

A note on weapons and armour: We do not add weapons and armour to monsters through the Editor. This is done through Hero Lab just like you do with a character. Ignore those for now. That's a different tutorial. 

Now repeat the steps above to create as many special abilities and actions as you have time to provide. The more people we get doing this the quicker we all benefit. 

Update the [tracking board](https://github.com/Sklore/HL_DD_5e_Colab/projects/3?add_cards_query=is%3Aopen) to let us know what you have done and Joshua will be in contact to take you to the next step of uploading your changes to GitHub.

## **Additional information**

Of course, many abilities do not fit the above description and there are many exceptions to these guidelines. These will require additional configuration. We will discuss them now: 

# **Legendary Actions**
For these you need to set how many Legendary Actions are used when the ability is used. Set these using the Legendary Actions drop down within the Racial Special thing. The Feature Type for these is 'Legendary'. You don't need to worry about the instructional text at the start of the Legendary actions part of the stat block. Hero Lab adds this all in itself so just make the individual Legendary Actions. 

# **Limited Use Abilities**
There will be some Racial Specials that have limited uses. 2/day or Recharge 5-6 for example. Just follow the basic steps of adding a special ability but do NOT include the limited use text in the name. Hero Lab adds this itself. See below on how to set these up. 

1) Follow the basic instructions for adding a special ability.
2) Do NOT include the limited use text in the name. So when adding the ability "Lightning Strike (Recharge 6)" the name will be "Lightning Strike". 
3) For charged abilities: Scroll down and find the box for "Base Charges". Here you will set charges. So, if the ability can be used twice a day you will type "2". Adjust "Usage Period" as well. 
4) For abilities with a recharge adjust "Recharge". So for instance, for the Lightning Strike ability above I select "5-6".

# **Multiattacks**
On the race editor after natural attacks you should see a dropdown for multiattack. If you choose multiattack you have to type the multiattack text in the field below that in order for it to show up. 

1) Select "Multiattack" from the Multiattack ability dropdown menu.
2) Type the multiattack ability text from the monster profile in "Multiattack Text".
3) Test Now!

# **Natural Attacks**
The Natural Attacks also need to be added. These are things like 'Bite' that are added to the monsters abilities and not as a weapon. They are easy to add and can be added via the Race thing. 
1. Click Race > Race and select your monster from the list.
2. Click the Natural Attack's Edit button.
3. Click the "Click to add another bootstrap" button to add a Bootstrap (Bootstrap is basically a fancy term for saying I want to connect this thing to another thing).
4. Search the list for the Natural Attack you need to add. Although many of the standard attacks are already in the list, it might occur that there is no match. In that case just select something similar and adjust the name.
5. A screen opens allowing you to configure the attack. Herolab automatically fills in all relevant values based on the monsters stats and levels but you can adjust those calculations. Lets take this Natural Attack as an example:

> Bite. Melee Weapon Attack: +17 to hit, reach 20 ft., one target. Hit: 28 (4d8+10) piercing damage.

6. Set # Dice to the number of dice that needs to be rolled. (so "4" in our example)
7. Set the Dice # Sides to the type of dice that needs to be rolled. ("8" because it uses D8)
8. Set the Reach to 20 to reflect the 20ft. range. (not that this works differently with range attacks! See "Range Natural Attacks" below)
9. Most attacks use a damage type. Select the one that is required in "override damage". 
10. Adjust anything else you need to change. Note that for the ability above this is all I needed. Hero Lab managed the rest of the calculation. You can click Test Now and lookup the monster in Hero Lab to see the impact of your changes. I usually have the monster up in an open portfolio so that I can review the changes as I make them to a monster. 

# **Range Natural attacks:**

As a bit of a more advanced lesson. Lets say you needed to add the following ability. It is considered a Natural Attack within Hero Lab. 

> Spit Rock. Ranged Weapon Attack: +17 to hit, range 120/240 ft., one target. Hit: 31 (6d8+10) bludgeoning damage.
> So i added the Natural Attack using the same process I mention above. I used 'wOtherRng' at the Natural Attack thing that I bootstrap to my monster. When I loaded this up in Hero Lab though it had a range of 0ft. I needed it to show the 120/240ft.

![](https://i.imgur.com/nmIGN4N.png)

You will quickly find out that the Reach option within the wOtherRng config will not work. So you need to find out what field to modify on this bootstrapped item in order to modify it. This is how I did that. 

1. From within HLC make sure Data File Debugging is enabled. You do this from HLC > Develop > Enable Data File Debugging.
2. This enables the ability to right click on elements within Hero Lab and obtain more information. 
3. Right click on the Spit Rock ability that I made. 
4. Click Show Debug Fields for Spit Rock (Zaratan)
4. This lists all the field options that can be set for the Spit Rock thing that is bootstrapped to my Zaratan.
5. Search for Range
6. Locate the Fields for what you want to modify. In my case I need to set the Normal and Long Range for this ability so I was looking for wRangeLong and wRangeNorm.

![](https://i.imgur.com/72YDoMf.png)

7. Back within the Editor go monster (Race > Race > Locate monster in list
8. Select Natural Attacks and click the Fields button on the natural attack that you want to modify. For me that was the Spit Rock attack. 
9. Add 2x fields. 
10. For the first one - Field Id: wRangeLong | Value: 240 | Assign
11. For the second one - Field Id: wRangeNorm | Value: 120 | Assign

![](https://i.imgur.com/L3SItCr.png)

12. Click ok and then ok and then click Test Now to confirm your changes and review them in HLC to confirm they worked. 

![](https://imgur.com/Kc67C6m)

Also of note is the field wAttRanged, which will add to the attack roll modifier for ranged attacks. The standard wAttack field will not work for ranged weapons attacks.

# **Natural attacks and Finesse**

While most melee attacks are strength-based there will be some that use dexterity. In that case you need to add a "Tag" to the attack: 

1) Open the natural attacks screen and click "Tags". 
2) Click "Click to add another tag" to add an extra tag. 
3) Type "wProperty" for GroupID and "Finesse" for Tag Id.
4) Click OK and OK. The natural attack now uses dexterity.

# **Innate Spellcasting**

1. Locate your monster in the Hero Lab Editor (Race > Race > Locate monster in list)
2. Click the Spellcasting Helper button. Select "Click to add another bootstrap"
3. Tick Innate Spellcasting and click OK and then OK.
4. Back in the monster screen, click the "Innate Spells" Edit button. Again click "Click to add another bootstrap".
5. Tick the spells the monster knows and click OK. The spells will all have been added to the bootstrap list. Time to configure them. 
6. Set the Total Charges and Usage Period? and click OK.
7. In monster profile don't forget to set the "Spellcasting Attribute" to the required attribute. 

Example:
For At Will spells just change Usage Period? at At Will.
For 2/day set Total Charges to 2 and Usage Period? to /day.

For the specific monster I was working on I had an additional challenge. 

Quote:
At will: alter self (can become Medium when changing her appearance), detect evil and good, fireball, invisibility (self only), wall of fire
3/day each: blade barrier, dispel evil and good, finger of death

By adding the Innate Spells to the monster all that was displayed by default is the Alter Self spell name. In order to add the additional text I needed to make a further change. 

1. From within HLC make sure Data File Debugging is enabled. You do this from HLC > Develop > Enable Data File Debugging.
2. This enables the ability to right click on elements within Hero Lab and obtain more information. 
3. Right click the spell I want to modify (Alter Self) form the In-Play column and select Show Debug Fields for Alter Self (Zariel)
4. Search the list for fields that contain the word 'Name'.
5. Locate one that sounds like the one you need to change. This can take some testing sometimes. In this case it was the sNameMod that I needed to modify so I noted that down. 

![](https://i.imgur.com/MvXJxCa.png)

6. Go back into the Editor and open up the monster. 
7. Click the Innate Spellcasting button and locate the spell you want to modify. 
8. Click the Fields button. 
9. Click to Add another Field.
10. Set Field Id: sNameMod | Value: can become Medium when changing her appearance | Assign
11. Click OK and OK
12. Click Test Now and check the changes in HLC. As you can see the name is now modified in the various locations that you can see the spell name within HLC. Note that HLC added the ( and ) itself. All I needed to add was the additional text I wanted to display.

![](https://i.imgur.com/dqCRl7Y.png)

# **Adding special information to spells**

Oftentimes there will be adjustments to spells in the monster profile. Lets take the following example:

> Alter Self (can become Medium when changing his appearance)

1) Find the spell in the list of spells (under "Innate spells" in the monster page).
2) Click "Fields"
3) Click "Click to add another field"
4) Add a field with Field Id as "sNameMod" and enter the custom text in Value. In our example we'd type "can become Medium when changing his appearance".

Important: leave out any brackets. HL will add these automatically for you. 


# **Changing ability names**

Getting a bit more technical now but yes yes you can. Take note that this does not only apply to Natural Attacks. The scripting in Hero Lab is bloody powerful. 
1. The screen you were configuring above has some buttons on the right. One of which is called Fields. Click that. 
2. Click to add another field x2. 
3. Set the first Field Id: to sbName and the Value to <your custom Natural Attacks name>. The drop down should remain as Assign. 
4. Set the second Field Id: to wShortName and the Value to <your custom Natural Attacks name>. The drop down should remain as Assign. 
5. Why did you do that twice? Hero Lab has different copies of names to allow it to use them in different views. The wShortName is the name that appears in the Armory Column and the Weapons tab within HLC while the sbName is the one that is used in the StatBlock (Ctrl K > Show statblock summary window).

Having monsters with Variants:

Sometimes you will run into a monster with a "Variant" ability. There are two ways to go about these:

1. You can go to the Var. Racial Trt tab and do a New (Copy) and there should be some examples of Summoner that you can look at. Usually you create the variant and create the Summon Devil special ability and bootstrap it to the Var. Racial Trt. 

2. After you get a base amnizu in, make a copy of it and give it the name "Amnizu (variant)" and create/bootstrap the summon devil to it. 

I usually use #1 if the CR doesn't change for the variant and #2 if the CR does change because changing the CR in the variant racial trait requires extra scripting.







### **Not sorted yet:**

As you get more comfortable with the process you will quickly learn that you may be able to reduce your efforts by searching the Racial Special Abilities list before you make a new one. 

Many of the Racial Special Abilities get reused in monster stat blocks. Amphibious for example. We have god knows how many copies of that available. As long as the thing has the 5C in the name you know it is part of the community pack already. So linking to that won't cause any issues for the user so you can safely re-use it. 

Note however that the description texts may not match what you need so it's a good idea to check them once you have added one by looking the monster up in Hero Lab.


Further info on Natural Attacks: 



For the stab and strike, what you do is choose "Other Melee Natural Attack" under Natural Attacks and put in the information. To the right of each attack are 4 buttons, one is a button that says "Fields". If you click that button you must add 2 fields:

#1: 
Field ID: livename Value: Stab
#2
Field ID: sbName Value: Stab

You repeat this for each Natural Attack that isn't already defined. 
If the attack bonus looks to be Dex based instead of Str, the easiest way to change this is to probably use the tag "Property.wFinesse" to it. 

Many of the Racial Abilities that are missing the creature name are looking for you to add a Field to the ability after you bootstrap it (like the Natural attacks above) - you have to add:
Field ID: abText
Value: CreatureName
Where CreatureName is the simple name like kruthic

More info: 

You're looking at two fields - wRangeNorm and wRangeLong for ranged attacks. 

When Joshua says to look at special abilities and make copies, he's often referring to the other non-attack things like Pounce, False Appearance or any of the "traits" that can appear either in the Traits area or in the Actions/Reactions/Legendary Actions areas of a statblock that aren't necessarily melee or ranged attacks. If you do a New (Copy) of one of these it becomes a stand-alone copy that you can change whatever you want about it. A lot of things like False Appearance are sometimes hard to give a "generic" version of, so it's just easy and quick to make a copy that has the right wording and attach it.


![](https://i.imgur.com/8CIbu3h.png)



Legendary Resistance:

Ok this monster keeps presenting learning opportunities. I needed to add this:

Quote:
Legendary Resistance (3/Day). If Zariel fails a saving throw, she can choose to succeed instead.
Instead of re-creating Legendary Resistance as I know it has already been made multiple times I simply bootstrapped it to my monster. 

1. Monster > Racial Special Abilities > Click to add another bootstrap > Search for Legendary Resistance > There are 18 to pick from! > I went from the one that sounded like it was the first one made. raLegResis > The lack of the 5C or any other identifier in the name tells me this was likely made by LWD so I picked this one. 
2. I then click OK and OK and Test Now to save my changes and load the monster in HLC. 
3. When loaded I noticed that Legendary Resistance was added and the description matched my needs but it could only be used 1/day. I needed it to be used 3/day. 
4. Right click on the Legendary Resistance in the Specials column in HLC and click Show Debug Fields for Legendary Resistance (1/day). 
5. Search through the list for something that has a value of 1. 
6. I found abUserVal = 1 and noted down that name. 
7. Back in the Editor I clicked on Racial Special Abilities and located Legendary Resistance in the list. I clicked on Fields. 
8. I clicked to add another field and set the following:
Field Id: abUserVale | Value: 3 | Assign
9. I clicked OK > OK > Test Now and confirmed the change was successful in HLC.

Weapons & Proficiency: 

If you see a monster that is going to need to carry a weapon or wear armour we need to add proficiency to use that item. With monsters you can add specific proficiency to use specific weapons and armour. I'm not a fan of this as Hero Lab lets you change weapons and armour so easily so best to make the monsters capable of using other stuff. 

The monster I'm making can use a Longsword and a Jevelin. Longsword is a Martial Melee Weapon while Javelin is a Simple Melee Weapon. Thus I will add Martial Weapon Proficiency as it is higher. 

To do this locate the monster in Race > Race > Monster Name

Tick the option you want them to have (Martial Weapons) and click OK > OK > Test Now! to apply the changes.

Now the monster can pick the weapons within Hero Lab and will be proficient in them.


Add Bonus Damage to attack (for instance psychic)

how do I add bonus damage. For instance I have a pseudopod attack: 

Pseudopod. Melee Weapon Attack: +7 to hit, reach 5 ft., one target. Hit: 7 (1d6+4) bludgeoning damage plus 5 (2d4) psychic damage.
You can add additional damage from the Natural Damage config screen. Anything entered here is appended to the same sentence. 

Anything added to the On-Hit effects occurs after a full stop as a new sentence. 

![](https://i.imgur.com/dNICNAs.png)

About bonus damage/fields and ()


