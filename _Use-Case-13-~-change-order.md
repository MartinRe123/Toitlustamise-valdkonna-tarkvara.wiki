**Functional requirements covered:**

12. The Section worker should be able to modify previously made orders of meals from the kitchen

**Primary actor:** Section worker, administrator (when chosen, what department he/she represents).

**Preconditions:** the user has logged in to the application

**Success scenario:** 

1. The user clicks the button "Menüüd ja tellimused"
2. The selects a date and clicks on the selected date (Today and future dates are only displayed. Link must say, that the menu is already created for that date, otherwise user will be directed to menu creation page).
3. User directed to a page where all the info about the selected order is displayed. 
4. User clicks on "Muuda tellimust" link.
5. User is directed to a page where all the previously selected foods with quantites are already been inserted to the form.
6. User makes desired modification to order.
7. The user clicks the button "Salvesta muudatus"

**Alternative scenarios:**

***a) User likes to remove previously made selection***

1. User clicks on activated checkbox.

2. Box with information about quantity disappears.

3. System removes food from order list.

***b) User clicks "Saada tellimus" without choosing anything***

1. User clicks "Saada tellimus" button.

2. System displays a message that food ordering must be done atleast for one meal.

***c) User inserts invalid ammount for food choice***

1. User clicks on one of the many checkboxes.

2. User inserts number 0, letters/symbols, or leaves quantity field empty.

3. User clicks "Saada tellimus" button.

4. System displays a message that the selected food has invalid quantity.

**Postconditions:**

1. After success (main success scenario), user will be directed to a page where all the info about the modified menu is displayed.

2. After failure (alternative scenarios b and c), user will remain on the same page and is allowed to fix all the mistakes.


**Related issue:** [Making changes in orders] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/38)