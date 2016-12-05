**Functional requirements covered:**

15. The user should be able to see daily reports

NB! Heroku will display ingredients differently because one neccesary function did not work in Heroku. "Kapsas" and "kapsas" are two different things in Heroku and quantities will not be added together.

**Primary actor:** all users of the application's

**Preconditions:** the user of the application's has logged in

**Success scenario:** 

1. The user clicks the "Raportid" button.
2. The user enters starting date (past dates are enabled including present date) and end date (depends on starting date: min value is past date and max value is present date) to filter out certain reports.
3. The user chooses a certain hospital department (department will be added to the list if there is atleast one order by that department in database).
4. The user clicks the button "Otsi".
5. The user can see a certain date interval of menus and quantity of products used (if one ingredient has been inserted in both units (kg and l), then "(2)" mark will appear after one of the ingredients).

**Alternative scenario(s):**

***a) A report of a certain date doesn't exist***

1. The user has clicked "Otsi" button, but the filtering didn't find any reports
2. System displays a message, that no orders were found.

**Postconditions:**

1. After success (main success scenario), user will remain on the same page and all the information is displayed on the page.

2. After failure (alternative scenario a), user will remain on the same page and can search again or leave the page.

**Related issue:** [View for reports] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/19)