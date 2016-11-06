**Functional requirements covered:**

12. The Hospital department worker should be able to make orders of meals from the kitchen

**Primary actor:** Hospital Section worker, administartor with selected department

**Preconditions:** the user has logged in to the application

**Success scenario:** 

1. The user clicks the button "Menüüd ja tellimused"
2. System displays different dates. (Today and future dates. Ordering is possible only on displayed dates. Dates where order has been done, are also displayed, but with notification)
3. User selects a date and clicks on it.
4. System directs user to a page where ordering can be completed for selected date.
5. User can see what every food contains by holding cursor on corresponding foods name, a small box will appear with information about that food.
6. The user chooses foods for breakfast and/or lunch and/or supper by clicking on corresponding checkboxes (Multiple choices can be made for each meal and atleast one meal must be chosen). A textbox for quantity appears near the activated checkbox and user inserts the quantity of selected food there (default value 1).
7. If user likes to specify something, then he/she can leave a comment in the "Lisamärkused" section (not required).
8. If the food choice is final, the user clicks "Saada tellimus" button.
9. System sends order to the database.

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

1. After success (main success scenario), user will be directed to "Menüüd ja tellimused" page.

2. After failure (alternative scenarios b and c), user will remain on the same page and is allowed to fix all the mistakes.


**Related issue:** [Making orders of meals] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/37)