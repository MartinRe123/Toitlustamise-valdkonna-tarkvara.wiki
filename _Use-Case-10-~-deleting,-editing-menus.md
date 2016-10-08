**Functional requirements covered:**

10. The Kitchen worker should be able to delete and edit menus

**Primary actor:** application's user - Kitchen worker, Administrator

**Preconditions:** the user "Kitchen worker" has logged in and is on the "Menüüd" page of the application

**Success scenario:** 

***Editing menus***

1. The user selects a menu from menus list.

2. User clicks on "Muuda menüüd" button.

3. System makes menu editable.

4. User changes values in menu.

5. User clicks on "Salvesta muudatused" button.

6. System saves all the changes.

***Deleting menus***

1. The user selects a menu from menus list.

2. User clicks on "Kustuta menüü" button.

3. System displays a notification about deleting a menu.

4. User clicks on "Kustuta" button.

5. System deletes the selected menu.

**Alternative scenario(s):**

***a) User accidentally clicks on "Kustuta menüü" button***

1. The user clicks on "Kustuta menüü" button.

2. System displays a notification about deleting a menu.

3. User clicks on "Tühista" button.

**Related issue:** 

[Deleting kitchen menu] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/26)

[Editing kitchen menu] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/39)