**Functional requirements covered:** 

9. The Kitchen worker should be able to create kitchen menus

**Primary actors:** Kitchen worker, Admin

**Preconditions:** User is logged in with Köök or Admin account.

**Main success scenario:**

*User clicks on „Lisa uus menüü“ button
* System will display a new form  with fields for breakfast, lunch and supper.
* User selects date of the menu in „Kuupäev“ field.
* User inserts food choises in food name box for „hommikusöök“, „lõunasöök“, „õhtusöök“ (breakfast, lunch, supper) and inserts info about what the food contains in a separate box near the food name box..
* User clicks on button (button with +) near the last inserted food under brakfast/lunch/supper.
* New fields (food name and info) appear under the last inserted food.
* User inserts another food name and info in newly created fields.
* User clicks „Valmis“ button and the menu is created and sent to database.

**Alternative scenario:**

***a) User does not fill some/all fields***

1. User leaves some/all fields empty and clicks on "Valmis" button.

2.1. System will display a notifiation, if all the fields are empty.

2.2. System will save all the correctly inserted fields (both food name and info are filled) and ignores partially filled information (food without description).


**Related issue:** [System to create kitchen menus] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/17)