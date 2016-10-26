**Functional requirements covered:**

12. The Hospital Section worker should be able to make orders of meals from the kitchen

**Primary actor:** Hospital Section worker

**Preconditions:** the user (Hospital Section worker) has logged in to the application

**Success scenario:** 

1. The user clicks the button "Tellimus"
2. System displays different dates. (Ordering is possible only on displayed dates. Dates where order has been done, are also displayed, but with notification)
3. User selects a date.
4. System directs user to a page where ordering can be completed for selected date.
5. The user chooses foods for breakfast, lunch and supper. (Multiple choices can be made for each meal)
6. If the choice is final, the user clicks "Saada tellimus".
7. System sends order to the database.

**Alternative scenario(s):**

***a) There are no dates to choose***

1. The user clicks on the button "Tellimus".
2. System cannot find any date, where ordering can be done and displays a notification, that kitchen has not uploaded any menus.

**Related issue:** [Making orders of meals] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/37)