This page contains the tutorial information for entering monsters into Hero Labs. Most of it was written bij Joshua Plunkett. It is aimed at people who have zero coding experience but want to help out.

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
3. This is where we are tracking our progress on this book. 
4. Leave a comment stating what monster(s) you are going to work on. GitHub allows many people to work on the same content at the same time so if there are multiple people working the file it's important to remain coordinated. 
5. Open Hero Lab
6. Enabled Data File Debugging (Develop > Enable Data File Debugging) (This just enables more advanced features. You can right click on things within Hero Lab to find out that things name for example)
7. Open the Hero Lab Editor (Tools > Show Editor)
8. Open the MTOF file (File > Open Data File > C:\ProgramData\Hero Lab\data\5e > COM_5ePack_MTOF - Monsters.User)
9. This opens all the Monsters in the Editor. 


## **Second step: Entering Monsters in Hero Lab**

1. Click Race > Race to see a list of all the monsters. 

![](https://i.imgur.com/DU6sfL3.png)

2. Note that the majority of the work is complete. What needs to be completed is special abilities, actions, reactions, lair actions. They are not configured in the same 'thing' as a monster but made as new 'things' and linked back to the monster 'thing'. Yes 'thing' is a technical term for an object within Hero Lab.
3. Pick the monster you want to do. 
4. Click on Race > Racial Special
5. This is where the special abilities are done. 
6. Check your monster stat block to see what needs to be added. If I'm doing the Adult Oblex for example all of these need to be made:
![](https://i.imgur.com/oJRfwrh.png)
7. You make these one at a time in the editor. 

**## So How Do I Make This Stuff?**
1. Click New (Blank) for the new ability you are making. 
2. In the Name you type the name. 
3. In the description you type the description.
3.a IMPORTANTWe do not include descriptive text. Only the mechanical elements of the description. We change the text by 10%.
4. You give it a unique ID. 
4.a IMPORTANT Please use the naming convention of ra5C<AbilityName>. This tells us that this thing belongs to the Community Pack. You can set the 5C bit to automatically appear by going Tools > Set User Identifier > 5C > Ok
Note: hero lab currently allows names up to 20 characters long but we have got wind that this will be changed back to 17. Therefore please limit your unique ids to 17 characters. 
5. Set the Feature Type per the stat block. This is a Special Ability in the stat block so I tick 'Special'.
6. Click Test Now.
7. Congratulations you just made a Special Ability. 
8. You can make as many things as you like this way. They are not yet linked to the monsters. 
