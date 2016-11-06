**Functional requirements covered:**

11. The kitchen worker should be able to see the orders of different hospital sections.

**Primary actor:** kitchen worker, admin (when selected "chef" role)

**Preconditions:** user is logged in

**Success scenario:**

1. User clicks on "Menüüd ja tellimused" button.
2. User will be directed to a page where all the menu dates of created menus are displayed (today and future).
3. User selects a date and clicks on "Kõik tellimused" button.
4. User is directed to a page where all the orders of the selected dates are displayed.

**Alternative scenario(s):**

***a) No information is found***

1. Empty page will be displayed because departments have not made any orders yet.

**Postconditions:**

1. User can see the information after completing all the necessary steps in main success scenario.

**Related issue:** [Viewing all the orders of selected date] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/65)