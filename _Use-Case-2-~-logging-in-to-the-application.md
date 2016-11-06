**Functional requirements covered:**

   - 2. The user (Admin, Kitchen worker or Hospital Section worker) should be able to log in to the application

**Primary actor:** application's user (Admin, Kitchen worker or department worker)

**Preconditions:** the user is on the login page (all users, who are not logged in and are trying to use the application, are directed to that page).

**Success scenario:** 

1. Two empty fields are shown:
  * "Kasutajanimi" field
  * "Parool" field
2. The user enters their username to the "Kasutajanimi" field (required field).
3. The user enters their password to the "Parool" field (required field).
4. The user clicks the button "Logi sisse" to confirm logging in to the application 

**Alernative scenario(s)**

***a) Invalid username/password***

1. User enters invalid username/password.
2. System detects that this username does not exist or password is not correct.
3. System displays a notification to user.

**Postconditions:** 

a) After successful login, user is directed to home page.

b) After unsuccessful login form is displayed again.

**Related issue:** [Create a log in page] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/2)