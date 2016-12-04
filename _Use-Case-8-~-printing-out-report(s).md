..**Functional requirements covered:**

8. The user should be able to print out a report or multiple reports.

**Primary actor:** admin, department worker, kitchen worker

**Preconditions:** user is logged in

**Success scenario:** 

1. User clicks on "Reports" button on left sidebar.
2. User is directed to a page where reports can be seen.
3. User uses filtering to select certain dates and orders.
4. System displays information on the page.
5. User clicks on "Prindi" button.
6. Information is sent to connected printer.

**Alternative scenario(s):**

***a) No information is found***

1. The application can't get any data from database because orders do not meet the criteria of filtering.
2. Notification is displayed.

**Postconditions:**

1. User stays on the same page during the filtering process. Application will display a new window after user has clicked on "Prindi" button.

**Related issue:** [Printing reports] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/64)