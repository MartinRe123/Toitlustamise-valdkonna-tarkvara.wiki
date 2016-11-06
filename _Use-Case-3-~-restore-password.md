**Functional requirements covered:**

   - 3. The user should be able to restore password if it has been forgotten or got lost for some reason

**Primary actor:** application's user - Admin, Kitchen worker or Hospital Section worker

**Preconditions:** the application's user is on the page https://toit.valgahaigla.ee/ and is unable to log in (see functionality number 2)

**Success scenario:** 

1. The user clicks the button "Unustasin parooli"
2. The user enters their e-mail address
3. The user will receive an e-mail within 1 minute with a new password
4. The user logs in to their e-mail account and sees the new password
5. The user goes to the https://toit.valgahaigla.ee/ page
6. The user clicks the button "Logi sisse"
7. The user enters their username to the "Kasutajanimi" field and the new password to the "Parool" field 
8. The user has logged in successfully

**Alternative scenario(s)**

***a) Entering wrong e-mail address***

1. User enters an e-mail address.
2. System detects that the e-mail is not used in registration before.
3. System displays a message to the user.

**Postconditions:**

1. The password is changed.

**Related issue:** [Creating a password restoring option] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/13)