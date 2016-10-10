**Functional requirements covered:** 

9. The Kitchen worker should be able to create kitchen menus

**Primary actors:** Kitchen worker, Admin

**Preconditions:** User is logged in with Köök or Admin account.

**Main success scenario:**

*User clicks on „Lisa uus menüü“ button
* System will display a new form  with fields
* User inserts date of the menu in „kuupäev“ field
* User inserts food choises under „hommikusöök“, „lõuna“, „õhtusöök“ fields. (breakfast, lunch, supper)
* User clicks on button near the name of food (button with +) 
* Small box appears and user inserts what the food contains
* User clicks „valmis“ button and the menu is created

**Alternative scenario:**

***a) User likes to add another menu with different date ***

1. User clicks on „Lisa veel üks menüü“ button
2. System will add another menu from under the last menu form
3. See main success scenario steps


**Related issue:** [System to create kitchen menus] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/17)