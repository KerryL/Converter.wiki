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

Existing units may be edited by selecting the desired group from the **Visible Groups** list, then double-clicking on the desired unit.  Editing units is very similar to [adding units,](https://github.com/KerryL/Converter/wiki/Using-Converter#adding-units) although only the quantity text boxes may be edited.  To change the name of either unit or to delete a unit, the user will need to [edit the conversions.xml file directly](https://github.com/KerryL/Converter/wiki/Using-Converter#advanced).

## Advanced
Whenever possible, it is best to make modifications to the conversion definitions by using the methods described above.  There are cases, however, where the built-in methods do not provide the means to achieve the desired result.

All of the conversion information is stored in _conversions.xml_, which must be located in the same directory as the executable file.  Before editing the conversion.xml file, it is highly recommended that a backup copy is created.  There are a number of possible pitfalls (discussed below), and it is good to have the conversions backed up, just in case.

### XML Format
There are three XML tags used to describe the conversions:
* CONVSERSIONS
This is the root node, and as with all XML documents, there must be exactly one of these tags, and it must encapsulate the entire body of the document.

* GROUP

* EQUIV

### Pitfalls
alphabetical order?

### Adding Non-Scaling Conversions

### Fixing Misspellings

### Deleting Units