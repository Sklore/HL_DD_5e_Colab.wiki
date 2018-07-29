Creating a monster is one of the easier things you can do in HLC because it does not require a great deal of technical knowledge. You will not likely need to do any scripting for example. Monsters are generally designed to be static information so you just need to learn how to configure them in the Hero Lab Editor. 

No two monsters are the same. For that reason it's not possible to provide a single tutorial that covers everything. With that in mind here are a few examples of real monsters. 

### Example Videos
- [How to add a monster 1](https://youtu.be/35il_fxJYII)
- [How to add a monster 2](https://youtu.be/v7jcsQMzdL0)

### Step by Step Example
Let's step through creating a monster to see how it's done. For this example I will use the Goblin from the 5e SRD.

![Goblin](https://i.imgur.com/4yh3Cnf.png)

1. Start Hero Lab Classic and open the Hero Lab Editor (Hero Lab > Tools > Show Editor)
2. Create a new data file to work on (File > New Data File).
2.a Of course you can open an existing Data File and add to that also. But you should not modify D&D 5e Community Pack for personal changes. If you do your changes will be over-ridden the next time the Community Pack is updated. 
3. Create the Race thing for the Golbin (Race > Race > New (Blank).

![Example 1](https://i.imgur.com/9e4INia.png)

4. Change the name to match the monster. 
5. Create a Unique ID for the monster. Every thing in HLC has a unique name. Take note of the naming conventions used and try to use them for any content you make. All races start with 'r' for example followed by a code that identifies who made the thing. The 5e Community Pack use '5C'. For your personal stuff use something custom like your initials. Then follows a description of the thing you are creating. The name I would use in this example is 'r5CGoblin'. Limit your names to 17 characters.
6. Type the description for the monster. 

![Example 2](https://i.imgur.com/eg9PcTd.png)

7. Now I generally proceed to move top to bottom of each column from left to right. With that process in mind:
8. The Goblin's hit points are listed as: 7 (2d6) so we need to set this up. 
Hit Dice: 2
Override Hit Dice Type: 6 (Not this will default based on the size of the monster so you don't have to put something here)
Default Starting HP: 7

8. Set the ability modifiers. The trick here is to start with 10 and add or subtract from 10 to get the required number. Using our Goblin example:
STR 8 (10 - 8 = -2) So enter -2 in Strength Modifier. 
DEX 14 (10 + 4 = 14) So enter 4 in Dexterity Modifier.  
CON 10 (10 is the default option so you can leave this blank)
INT 10 (10 is the default option so you can leave this blank)
WIS 8 (10 - 8 = -2) So enter -2 in Wisdom Modifier)
CHA 8 10 - 8 = -2) So enter -2 in Charisma Modifier) 

9. Now we need to set the speed. The Goblin's speed is 30. The default movement speed is 30. We therefore don't need to enter anything. If the speed was 20 we would enter 20. Note: If you enter 30 and click Test Now you will notice this goes back to being blank, don't panic, that's how it works. 
10. If the creature had other types of movement such as Burrowing, Climbing, Flight or Swimming you can set it using the Other Movement Type? button. Just tick what you need and then set the Speed? field to the distance. 

![Example 3](https://i.imgur.com/g7AWar2.png)

10. The Goblin is proficient in Stealth with a +6. So 