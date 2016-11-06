**Functional requirements covered:**

1. The user "Admin" should be able to create accounts for other users (admin, chef, department).

**Primary actor:** application's user - Admin

**Preconditions:** user "Admin" has logged into the application and has clicked "Registreerimine" button on the menu at left side of the application (user will be directed to registration page).

**Success scenario:** 

1. Administrator enters new username to the "Kasutajanimi" field (Required field. Only letters, numbers, underscores and dashes, no other symbols. Atleast 3 symbols long. Max length 18 symbols. Must be unique).
1. Administrator enters new password to the "Parool" field (Required field, atleast 8 symbols long).
2. Administrator enters password again to "Parool uuesti" field (Required field, value entered must be the same to "Parool" field).
3. Administrator enters e-mail address to the "E-mail" field (Required, must be in correct e-mail format. Must be unique).
4. Administrator selects a role for the new user account from the "Roll" dropdown menu (Admin, chef, or department. Default selection is Administrator).
   
   a)If selected role is "Osakond" (department worker), then "Osakonna nimi" field (which is disabled otherwise) is       
   enabled and user can insert a department name into the field (new user represents that department). 
5. Administrator clicks the button "Valmis".
6. System creates a new account with given information.

**Alternative scenario(s):**

***a) Mistake in password confirmation***

1. Administrator enters different passwords to the "Parool" and "Parool uuesti" fields.
2. System detects that the passwords are different and displays a notification.

***b) Username already in use***

1. System detects that entered username is already in use.
2. System displays a notification to Administrator.

***c) Username/passowrd/e-mail address does not meet the requirements***

1. System detects that username does not contain only letters and numbers and/or password is less than 8 characters long/and or e-mail address is not in correct format.
2. System displays a notification to Administrator.

***c) User likes to clear all the fields***

1. User decides to start from beginning and clicks on "Eemalda kõik" button.
2. System clears all the fields.
3. User starts inserting information from beginning.

**Postconditions:** Inserted information is saved to the database and new user account has been created. User "Admin" will be directed to page where a message about successful registration is displayed.

**Related issue:** [Create an account registering possibilty by the user Admin] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/12)