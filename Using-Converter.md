### Table of Contents
* [Main Screen](https://github.com/KerryL/Converter/wiki/Using-Converter#main-screen)
* [Options Dialog](https://github.com/KerryL/Converter/wiki/Using-Converter#options-dialog)
* [Advanced](https://github.com/KerryL/Converter/wiki/Using-Converter#advanced)

## Main Screen
TODO:  Insert image

This is the main screen in Converter.  Here, you can select categories using the tabs at the top of the window, then select the units to convert from on the left, and the units to convert to on the right.  As you enter a value in the input text box, the output value is updated to reflect that value converted into your specified units.

The **Swap** button inverts your selections for input and output units.

The **Options** button displays [the Options dialog](https://github.com/KerryL/Converter/wiki/Using-Converter#options-dialog).

The **Clipboard** button copies the output value to the clipboard.

## Options Dialog
TODO:  Insert image

The options dialog allows the user to specify which unit groups should be displayed on the main screen by checking or unchecking the groups listed in the **Visible Groups** list box.

Users can [create new groups](https://github.com/KerryL/Converter/wiki/Using-Converter#adding-groups) by clicking on the **New Group** button.

Users can [create new units](https://github.com/KerryL/Converter/wiki/Using-Converter#adding-units) within the selected group by clicking on the **New Unit** button.

Users can [edit existing units](https://github.com/KerryL/Converter/wiki/Using-Converter#editing-units) within the selected group by double-clicking on the unit in the **Units** list.

Changes are not applied until the user clicks the **OK** button, so if at any time it is desired to leave the dialog without enacting any changes, the user may click the **Cancel** button.

### Adding Groups
To add a group, click on the **New Group** button.  A dialog will prompt you to enter the name of the group.  A valid name is any string that does not already name an existing group.

After clicking OK, you will be prompted to create the first conversion for the new group.  This process is very similar to [adding a new unit to an existing group,](https://github.com/KerryL/Converter/wiki/Using-Converter#adding-units) except that you are required to type in the name of the second unit in addition to the first.

### Adding Units
TODO:  insert image

To add a new unit to a group, select the desired group in the **Visible Groups** list, then click the **New Unit** button.  A dialog will appear that will allow you to define your new unit.

There are four important fields on this dialog:
* Quantity of unit 1 text box
* Name of unit 1 text box
* Quantity of unit 2 text box
* Name of unit 2 combo box

The name of the first unit may not match any existing unit in the group.  Unless you are defining the first conversion for a new group, the combo box at the right will not allow you to specify a unit name that does not already exist.  This will ensure that Converter can convert from your new unit to every other unit in the group, without asking you to explicitly define these conversions.  You can insert unicode characters representing integer exponents by using the buttons provided in the lower left of the dialog.

The primary reason for providing two quantity text boxes instead of a single box for "conversion factor," is that we want conversion factors to be as easy to enter and check as possible, without consideration for the order in which new units are added.

For example, if one were adding units of _Day_ to the _Time_ group, in terms of the existing unit _Hour_, one would enter "Day" for the name of the new unit, "24" for the quantity of unit 2, and then select "Hour" in the combo box on the left.  The default value of "1" in the text box specifying the quantity of unit 1 may be left untouched.  If instead, the unit _Day_ already existed, and one were adding _Hour_ in terms of _Day_, it would be just as easy.  And next year, when there's a question about how the conversion was entered, looking at this dialog makes it very easy to confirm that the conversion is correct.

With only a single conversion factor text box, one of the above conversion factors would have been 1/24, or 0.0416666666....  This is more difficult to verify, and may actually contribute to less accurate conversions, as a result of rounding errors while reading the value from file and the possibility that the user did not specify exactly the maximum number of digits allowed by the software.  Thus, Good Practice for defining new units is that **Whenever possible, unit quantities should be entered as integers.**

Of course, it is also permissible to use non-unity quantities for both units.

### Editing Units
TODO: insert image

TODO:  What if the expression is too complicated?

Existing units may be edited by selecting the desired group from the **Visible Groups** list, then double-clicking on the desired unit.  Editing units is very similar to [adding units,](https://github.com/KerryL/Converter/wiki/Using-Converter#adding-units) although only the quantity text boxes may be edited.  To change the name of either unit or to delete a unit, the user will need to [edit the conversions.xml file directly](https://github.com/KerryL/Converter/wiki/Using-Converter#advanced).

## Advanced
Whenever possible, it is best to make modifications to the conversion definitions by using the methods described above.  There are cases, however, where the built-in methods do not provide the means to achieve the desired result.

All of the conversion information is stored in _conversions.xml_, which must be located in the same directory as the executable file.  Before editing the conversion.xml file, it is highly recommended that a backup copy is created.  There are a number of possible pitfalls (discussed below), and it is good to have the conversions backed up, just in case.

### XML Format
There are three XML tags used to describe the conversions:

#### CONVSERSIONS
This is the root node, and as with all XML documents, there must be exactly one of these tags, and it must encapsulate the entire body of the document.

#### GROUP
Groups are used to organize the conversions into sets that match the groups defined within the application.  The **NAME** attribute defines the name that will be displayed for the group in the application, and follows the same rules for group names described in [Adding Groups,](https://github.com/KerryL/Converter/wiki/Using-Converter#adding-groups) above.  The **DISPLAY** attribute can take values of either 0 or 1, and corresponds to [the state of the check boxes in the **Visible Groups** list box in the options dialog.](https://github.com/KerryL/Converter/wiki/Using-Converter#options-dialog)

#### EQUIV
While the application presents the user with a list of units in each category, the conversions.xml file actually contains a set of conversions, or equivalences, for each group.  Also unlike the scheme described in [Adding Units,](https://github.com/KerryL/Converter/wiki/Using-Converter#adding-units) a single equation is used here to describe the relation, instead of two quantity values.  This permits conversions that do not fit the x = a * y form.  **A_UNIT** is the name of the the first unit, **B_UNIT** is the name of the second unit, and **RELATION** contains the equation.  Each **RELATION** must have an equals sign with "a" on one side and "b" on the other.

### Pitfalls
There are several things that can make editing conversions.xml go badly.

Conversions are not defined between every unit in a group and every other unit in the group.  For example, in the conversions.xml on the files page, conversions are defined for _Hour_ to _Day_ and _Minute_ to _Hour_, but not _Minute_ to _Day_.  So when a user requests a conversion from _Minute_ to _Day_, Converter is actually converting from _Minute_ to _Hour_ and the _Hour_ to _Day_.  Two things can break this process:

* Changing the name of a unit in the path
* Removing a conversion in the path

If the user decides that instead of _Day_, the units should be called _Foobar_ and renames all occurrences of _Day_ to _Foobar_ in the _Time_ group, then there are no issues - BUT, if even one occurrence is missed, it can break the chain of conversions, and it may no longer be possible to convert _Minute_ to _Day_.

Similarly, if the user decides that _Minute_ should no longer be in the group, the user must conversions defined to or from _Minute_ are leafs in the group's spanning tree.  If they are not leafs, additional conversions will be required to ensure that all nodes can be reached from all other nodes (i.e. the conversions defined in the group must define a proper spanning tree after conversions involving _Minute_ are removed).

Generally, editing **RELATION** attributes is safe, but one must be very careful when performing other tasks.

### Changing the Ordering of Groups
When using Converter to add new groups, the groups are always added to conversions.xml so that groups appear in alphabetical order.  The order in which groups appear in conversions.xml is the same order that they will appear in Converter.  It is permissible to re-order groups if desired, although it is not recommended.

### Adding Non-Scaling Conversions
Adding conversions that do not fit the form of x = a * b is possible by editing the **RELATION** attribute of a conversion.  It is recommended that the conversion be created using the [options dialog](https://github.com/KerryL/Converter/wiki/Using-Converter#options-dialog) and then edited in conversions.xml, rather than creating the entire conversion by hand.  See the _Temperature_ group for examples of non-scaling conversions.

It is possible to create a conversion that is too simple for Converter's interpreter to understand.  When this happens, a warning dialog will appear.  It is recommended that _a_ and _b_ appear exactly once and appear on opposite sides of the equals sign in the **RELATION** attribute.

### Fixing Misspellings
As described above, unit names may be changed, as long a care is taken to change every occurrence of the unit name within a group's **EQUIV** tags.

### Deleting Units
Removing units from the list is one of the most difficult operations to perform in conversions.xml.  It is not recommended that this is done unless the user is sure that the **EQUIV** tag being removed corresponds to a leaf node.