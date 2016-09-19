**Functional requirements covered:**

10. The Kitchen workers hould be able to add detailed components to a certain meal (breakfast, lunch, supper) according to a certain day

**Primary actor:** application's user - Kitchen worker

**Preconditions:** the user "Kitchen worker" has logged in and is on the "Menüüd" page of the application

**Success scenario:** 

1. The user clicks the "+" button
2. The user enters the components by form: name - amount (grams)

**Alternative scenario(s):**

***a) User enters the components in a wrong form***

1. The user enters the component for example by the followwing form: amount - name
2. The application won't count the amount to the report page

**Related issue:** [Modifying kitchen menu] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/18)