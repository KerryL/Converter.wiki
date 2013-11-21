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

For example, if one were adding units of _Day_ to the _Time_ group, in terms of the existing unit _Hour_, one would enter "Day" for the name of the new unit, "24" for the quantity of unit 2, and then select "Hour" in the combo box on the left.  The default value of "1" in the text box specifying the quantity of unit 1 may be left untouched.

Accuracy of conversions, etc.
Good practice rule for defining new units:
`Whenever possible, use integer quantities`

### Editing Units

## Advanced
TODO:  Discuss direct modification of the conversions.xml file
fixing misspellings
deleting conversions
backup first!
adding more complex conversions (like temperatures)