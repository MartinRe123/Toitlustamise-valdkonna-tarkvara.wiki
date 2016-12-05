**Functional requirements covered:**

15. **Admin should be able to change department he/she is representing at the moment** 

**Primary actor:** admin (Department by default is unnamed department (empty string)).

**Preconditions:** the user of the application's has logged in.

**Success scenario:** 

1. User clicks the "Vaheta osakonda" button on sidebar.
2. User selects a new department from dropdown menu.
3. User clicks on "Vaheta" button.


**Alternative scenario(s):**

***a) No departments are shown in dropdown menu***

1. This happens when there are no other user accounts in the system with departments.
2. Administrator cannot change his/her department in that case.

**Postconditions:**

1. After success (main success scenario), user will be directed to home page.

**Related issue:** [Changing department] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/68)