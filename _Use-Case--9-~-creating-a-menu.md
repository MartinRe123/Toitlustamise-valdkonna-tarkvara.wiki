**Functional requirements covered:** 

9. The Kitchen worker should be able to create kitchen menus

**Primary actors:** Kitchen worker, Admin

**Preconditions:** User is logged in with Köök or Admin account.

**Main success scenario:**

*User clicks on „Lisa uus menüü“ button
* System will display a new form  with fields for breakfast, lunch and supper.
* User selects date of the menu in „Kuupäev“ field (past dates are disabled).
* User inserts food choises in food name box for „hommikusöök“, „lõunasöök“, „õhtusöök“ (breakfast, lunch, supper) and inserts info about what the food contains in a separate box near the food name box (each component with quantity on separate lines with following format: name(characters only) quantity(decimals with comma ",") unit(kg or l)).
* User clicks on button (button with +) near the last inserted food under breakfast/lunch/supper.
* New fields (food name and info) appear under the last inserted food.
* User inserts another food name and info in newly created fields.
* User clicks „Salvesta menüü“ button and the menu is created and sent to database.

**Alternative scenarios:**

***a) User does not fill some/all fields***

1. User leaves some/all fields empty and clicks on "Salvesta menüü" button.

2.1. System will display a notification, if all the fields are empty.

2.2. System will save all the correctly inserted fields (both food name and info are filled) and ignores partially filled information (food without description).

***b) User likes to remove previously inserted food***

1. User clears food name box and box for ingredients.

2. User clicks „Salvesta menüü“ button and the menu is created and sent to database without the previously deleted food.

***c) Menu for selected date has already been created***

1. User inserts all the necessary information to the menu form.

2. User clicks on "Salvesta menüü" button.

3. System notifies user that menu for the selected date has already been created. 

***d) Mistake in ingredients***

1. User inserts all the necessary information to the menu form.

2. User clicks on "Salvesta menüü" button.

3. System notifies user that ingredients are not written in correct format.

**Postconditions:**

a) After success (main success scenario, alternative scenario b), user will be directed to "Menüüd ja tellimused" page.

b) After failure (alternative scenarios a, c and d), user will remain on the same page and can fix mistakes.

**Related issue:** [System to create kitchen menus] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/17)