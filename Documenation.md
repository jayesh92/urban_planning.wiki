This page lists the steps to operate the Urban Planning Tool and a brief insights about the functionalities.

Currently, the game play is single-player. Before the main player starts, we have an option to tag places on the map. After tagging the role of the main player starts.

As soon as you fire the road, It prompts to enter the total budget of your road construction. Enter any amount in INR. This can also be changed later. From here, game first moves on to the tagging phase.

#### Tagging ####
* Select Tag Dataset
* Form will appear
    + Shape Field: If you want to enter a circular shaped property, enter `circle`, else enter `rectangle`.
    + Type Field: Enter `NGO` or `PVT` or `GOV`
    + Complete form with other details
    + **Note**: Leave radial distance empty if selecting `rectangle`
* Once you click "Enter"
    + If you have selected "circle", a Toast notification (Blue color) will appear on top-left to select a point.
    + If you have selected "rectangle", a Toast notification (Blue color) will appear on top-left to select   four points.
* Select as much points as the toast had mentioned
    + **Note**: for rectangle select points in clockwise fashion.
* After the selection of 1 point in case of circle and 4 in rectangle, Object will automatically be inserted. Toast (Green Color) corresponding to "Object inserted" will be shown.
* Click on "Finish" from top navigation bar, to move to next phase i.e, Road construction
* If you want to tag more, Click on "Reset" from top navigation bar and perform the same steps again.


#### Road construction ####

Currently, we do not consider any factors like sewage, flyovers, uneven terrain etc .For the current demo we have taken into consideration an area in Mumbai, India

* Click on **Draw Path**
* On the map canvas, select the points of your road.
* After this step, Click on **Process Path**
* All those properties which are objected by the construction of this road will be calculated and also the money demanded by them to negotiate will be shown.
* We can select **Construction Cost** to show what is the cost of road constructed till now.

### Negotiation ###

Once the road has been constructed, we have a feature to Negotiate. During this phase we provide a list of all those entities which are objected by your current cost and this tool helps to negotiate the amount to be paid to the property owner.

**Note**: We have only taken the obstruction cost during negotiation, construction cost of the said road has not been taken into account.

This has been modelled linearly and does not fall below the margin which was entered during the tagging of this object.

* Click on **Negotiate**
* Right pane with the list of properties which have any objection is shown
* Select any of the object and enter your amount, and click on submit
* Since, its currently modelled into the AI, the output messages are quite verbose and lets the player know what's going on in the game !

### Safe Path ###

This feature provides an AI generated safe-path, i.e., an alternate path which does not disturb any of the property owners who have raised objections.

* Click on **Safe Path**
* Right pane with the list of properties which have any objection is shown
* Select one or more of the properties and click submit
* A graphic visualization of which intermediate point needs to be moved where is shown and on hovering on the new suggestion bounces the obstruction raising entity.
