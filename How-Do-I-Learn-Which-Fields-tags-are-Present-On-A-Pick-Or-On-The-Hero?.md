#How Do I Learn Which Fields/tags are Present On A Pick Or On The Hero?

To look at the field values and tags present, use the Develop menu in hero lab and check "Enable Data File Debugging". Once that's enabled, you can right click on a pick (usually displayed as items within tables in the Hero Lab user interface) and select whether you want to copy the unique ID of that pick, see the fields and their values for it, or view the tags present on that pick.

For anything not immediately visible in the UI, like Class Helpers or other background picks, you can go to "Develop -> Floating Info Windows -> Show Selection Tags/Fields" to see the tags or fields for a pick.

#How Do I Know Which Tags to Manipulate?

The best way to learn what tags do is to look at something already doing what you want to do with a tag, and see the names of the tags present there. In many cases the name/unique ID of the tag will give you a good idea of its function, so start looking there and experiment by assigning those tags. You may also want to see how the tags on a pick react to changes on the hero.

For example, if you want to set up an ability that triggers only when you wear heavy armor, you might look at tags on the hero and see what new tags are added when they equip a set of Heavy Armor.