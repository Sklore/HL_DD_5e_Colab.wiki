To add Temporary hit points to a class feature, do the following:<BR>

1) Open the thing on the Editor.<BR>
2) Add a new bootstrap, choose the item PoolWlkBls<BR>
3) Insert the field "livename" and use it to put a name to the Temporary Hit Point Pool<BR>
4) Add a new tag Value.X where X is an unique identifier (see the table below):<BR>
5) Now, add a new Eval script to the thing with the following Settings:<BR><BR>

Phase: Final/500<BR>
Script Name: Calculate dark one's blessing temp Hp

Code:<BR>
<i>doneif (tagis[Helper.ShowSpec] = 0)<BR></i>
<i>doneif (tagis[Helper.Disable] <> 0)<BR></i>

<i>~do the math here</i><BR>
<i>var temphp as number</i><BR>
<i>temphp =</i> **(the amount of temp HP)**<BR>

<i>~Use this to add the result to the pool</i><BR>
<i>hero.findchild[TempHpPool,"Value.X"].field[thpMinAllw].value = temphp</i><BR>
<i>hero.findchild[TempHpPool,"Value.X"].field[thpMaxAllw].value = temphp</i><BR>

The idea behind the tag "Value.X" is to find the correct THP pool to add our values. Since some THP pools are added by feats, and due to the possibility of multiclassing, it is possible for a character to have more than one pool. So we use the Value.X tag to make sure we find the correct thp pool to edit.

The following table lists the values used, and where:

<table style="width:50%">
<tr>
<th>Class Feature</th>
<th>Value Tag</th>
<th>Source Book</th>
</tr>
<tr>
<td>Feat Inspiring Leader</td>
<td>Value.2</td>
<td>Players Handbook</td>
</tr>
<tr>
<td>Battlerager's Reckless Abandon</td>
<td>Value.3</td>
<td>Sword Coast Adventure Guide</td>
</tr>
<tr>
<td>Long Death Monk's Touch of Death</td>
<td>Value.4</td>
<td>Sword Coast Adventure Guide</td>
</tr>
<tr>
<td>Primeval Guardian's Guardian Soul.</td>
<td>Value.5</td>
<td>Unearthed Arcana - Ranger & Rogue Archetypes</td>
</tr>
<tr>
<td>Warlock Invocation Tomb of Levistus</td>
<td>Value.6</td>
<td>Unearthed Arcana - Warlock & Wizard</td>
</tr>
<tr>
<td>Radiant Resilience</td>
<td>Value.7</td>
<td>Unearthed Arcana - The Underdark</td>
</tr>
<tr>
<td>Symbiotic Entity</td>
<td>Value.8</td>
<td>Guildmaster’s Guide to Ravnica</td>
</tr>
<tr>
<td>Defensive Field</td>
<td>Value.9</td>
<td>Tasha's Cauldron of Everything</td>
</tr>
<tr>
<td>Grasping Tentacles</td>
<td>Value.10</td>
<td>Tasha's Cauldron of Everything</td>
</tr>
<tr>
<td>Call the Hunt</td>
<td>Value.11</td>
<td>Tasha's Cauldron of Everything</td>
</tr>
<tr>
<td>Guardian of Nature: Great Tree</td>
<td>Value.12</td>
<td>Xanathar's Guide to Everything</td>
</tr>
<tr>
<td>Tenser's Transformation</td>
<td>Value.13</td>
<td>Xanathar's Guide to Everything</td>
</tr>
<tr>
<td>Enhance Ability: Bear's Endurance</td>
<td>Value.14</td>
<td>Player's Handbook</td>
</tr>
<tr>
<td>Undead Warlock Form of Dread</td>
<td>Value.15</td>
<td>UA: 2020 Subclasses</td>
</tr>
<tr>
<td>Khrusor, Spear of Heliod</td>
<td>Value.16</td>
<td>Mythic Odysseys of Theros</td>
</tr>
<tr>
<td>Blessing of the Morninglord</td>
<td>Value.17</td>
<td>Icewind Dale: Rime of the Frostmaiden</td>
</tr>
<tr>
<td>Charm of the Adamant</td>
<td>Value.18</td>
<td>Baldur's Gate: Descent into Avernus</td>
</tr>
</table>