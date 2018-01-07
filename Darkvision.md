Some gear and features may manipulate Darkvision. 
Normally the code for darkvision loops through all the raDarkvis traits added to the character and selects the one with the highest value to display.

Some things like the Xanathar's Guide to Everything's Gloom Stalker feature Umbral Sight may state that "if you have darkvision already, increase the range by 30 feet." 

In order to create a feat that extends darkvision, you need to bootstrap the raDarkvis racial ability and on the bootstrap's fields, add the field abValue2 and set it to the extension.

In the case of the Gloom Stalker, this would look like field: abValue2  value: 30.  

This makes the code add 30 feet onto the longest darkvision that is added to the character. 