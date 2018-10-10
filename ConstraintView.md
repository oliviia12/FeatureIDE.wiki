The **Constaint View** for **FeatureIDE-projects** is a new way to manage the constraints from your FeatureModel. \
In this View all constraints from a Feature Model will be shown in a table.

![Constraint View:](https://github.com/oliviia12/FeatureIDE/wiki/viewPicture.png)

## 1: How to open the constraint view

To open the Constrant View just open your Eclipse with FeatureIDE and go to _**Window > Show View > Feature Model Constraints**_.

When you now open a Feature Model the constraints won't be visible in the Feature Diagram Editor anymore. Instead you see them in the Constaint View. If you close the ConstraintView, the constraints will be visible in the Feature Diagram Editor again. 

## 2: How to manage constraints in the Constraint View

The Constraint View was added to FeatureIDE to give users a better way to manage projects with a large amount of constraints.
With this View it will be much easier to group, search for, edit constraint and more.

**Searching for Constraints:** \
You can search for constraints by using the searchbox. You can access the searchbox by pressing _CTRL + F_ or just click on it. You can also search by typing in regular expressions (RegEx). The RegEx used for this search is the standard Java RegEx that can be use on a String (in Java). See here for more information: _https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html_ \
_**hint:** you may sort your constraints by adding Hashtags to the beginning of the description._

**Connection between Features and Constraints:** \
When selecting Features in the Feature Diagram Editor the Constraint View will only show the constraints that are connected to this Feature (i.e. constraints that contain the selected feature). This also works with multiple selection. \
On the other side, when you select a constraint in the Constraint View, the connected features will be highlighted in the Feature Diagram Editor. You can also use the "Focus on contained Features" function. This can be accessed when right clicking on a constraint and will collapse all features that are not connected with the constraint. 

**Constraint View Context Menu:** \
![Context Menu:](https://github.com/oliviia12/FeatureIDE/wiki/contextMenuPicture.png) \
The Context Menu is accessable by right-clicking on a Constraint in the table.
All available function there to the same as they do when you don't use the Constraint View. Functions are:
* Create Constraint \
_creates a new constraint with the Constraint Dialog_
* Focus on contained Features \
_collapses all features instead of the ones that are connected with the selected constraint_
* Focus on Explanation \
_collapses all features that are not connected to the explanation
* Edit Constraint \
_edit the selected constraint with the Constraint Dialog_
* Delete \
_deletes the selected constraint (multiple selection possible)_

**Constraint View ToolBar:** \
![ToolBar:](https://github.com/oliviia12/FeatureIDE/wiki/ToolBar.png) \
The toolbar on the upper right from the view got some nice functions, too:
* Show/Hide Collapsed Constraints \
_Shows/Hides constraints that are connected to collapsed features (hide on default)_
* Refresh View \
_refreshes the view_
* Create Constraint \
_creates a new constraint with the Constraint Dialog_ 

To learn more about these functions, look here: _https://github.com/FeatureIDE/FeatureIDE/wiki/Feature-Model-Editor-Context-Menus_

**Shortcuts:** \
Shortcuts exist for the following functions:
* set focus on the search box **[CTRL + F]**
* deselect the current selected constraint **[ESC]**
* Delete Constraint **[DEL]**
* Undo **[CTRL + Z]**
* Redo **[CTRL + SHIFT + Z]**
 



