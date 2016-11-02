**Functional requirements covered:**

12. The Hospital Section worker should be able to make orders of meals from the kitchen

**Primary actor:** Hospital Section worker

**Preconditions:** the user (Hospital Section worker) has logged in to the application

**Success scenario:** 

1. The user clicks the button "Tellimus"
2. System displays different dates. (Ordering is possible only on displayed dates. Dates where order has been done, are also displayed, but with notification)
3. User selects a date.
4. System directs user to a page where ordering can be completed for selected date.
5. User can see what every food contains by holding cursor on corresponding foods name, a small box will appear with information about that food.
6. The user chooses foods for breakfast, lunch and supper by clicking on corresponding checkboxes (Multiple choices can be made for each meal). A textbox for quantity appears near the activated checkbox and user inserts the quantity of selected food there.
7. If user likes to specify something, then he/she can leave a comment in the comment section.
8. If the food choice is final, the user clicks "Saada tellimus" button.
9. System sends order to the database.



**Related issue:** [Making orders of meals] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/37)