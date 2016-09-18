.**Functional requirements covered:**

1. The user "Admin" should be able to create accounts for Kitchen workers and Hospital Section workers

**Primary actor:** application's user - Admin

**Preconditions:** the user "Admin" has logged in and is on the "Loo uus kasutaja" page of the application

**Success scenario:** 

1. Administrator enters user e-mail address to the "E-mail" field.
1. Administrator enters username to the "Kasutajanimi" field (only letters and number, no other symbols)
2. Administrator enters to the "Parool" field a password (at least 8 characters long)
3. Administrator enters password again to the "Parool uuesti" field.
4. Administrator clicks the button "Kinnita".
5. System creates a new account with given information.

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

**Related issue:** [Create an account registering possibilty by the user Admin] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/12)