**Functional requirements covered:**

16. The user should be able to filter out older menus with diets

**Primary actor:** all the users of the application

**Preconditions:** the user has logged in to the application

**Success scenario:** 

1. The user clicks the button "Arhiiv"
2. The user enters the suitable dates and chooses a suitable hospital section
3. The use clicks the button "Otsi"
4. All the menus of the chosen hospital section and betwwen the chosen date interval are shown to the user

**Alternative scenario(s):**

***a) The user enters incorrect date form***

1. The user enters instead of the current date form (day/month/year) something else (for example month/day/year)
2. The filtered menus are either wrong or won't be displayed, because month number is <= 12, but user could have been entered 30 for example

**Related issue:** [Sorting system in archive] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/28)