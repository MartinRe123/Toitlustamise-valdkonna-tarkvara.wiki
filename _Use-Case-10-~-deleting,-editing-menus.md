**Functional requirements covered:**

10. The Kitchen worker should be able to delete and edit menus (If orders have been made for a menu and kitchen worker likes to delete/modify the menu, a notification will be displayed. Continuing the action will delete all the orders for that menu)

**Primary actor:** application's user - Kitchen worker, Administrator

**Preconditions:** the user "Kitchen worker" has logged in and has clicked on the "Menüüd ja tellimused" button on the left sidebar of the application.

**Success scenario:** 

***Editing menus***

1. The user selects a date from menus list and clicks on "Köögi menüü" link near selected date.

2. User clicks on "Muuda menüüd" button.

3. System makes menu editable (all previously inserted data is automatically inserted into the fields).

4. User changes values in menu.

5. User clicks on "Salvesta muudatuse" button.

6. System saves all the changes.

***Deleting menus***

1. The user selects a date from menus list and clicks on "Köögi menüü" link near selected date.

2. User clicks on "Kustuta menüü" button.

3. System displays a notification about deleting a menu.

4. User clicks on "OK" button.

5. System deletes the selected menu.

**Alternative scenario(s):**

***a) User accidentally clicks on "Kustuta menüü" button***

1. The user clicks on "Kustuta menüü" button.

2. System displays a notification about deleting a menu.

3. User clicks on "Tühista" button.


**Postconditions:**

1. Editing menu: After success (main scenario), user will be directed to the page where previously edited menu information is displayed.

2. Deleting menu: After success (main scenario), user will be directed to the "Menüüd ja tellimused" page. Otherwise (alternative scenario) user will remain on the same page he/she is and no changes are made.

**Related issue:** 

[Deleting kitchen menu] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/26)

[Editing kitchen menu] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/39)