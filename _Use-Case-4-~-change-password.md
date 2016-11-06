**Functional requirements covered:**

   - 4. The user should be able to change password

**Primary actor:** application's user - Admin, Kitchen worker or Hospital Section worker

**Preconditions:** the application's user has logged in 

**Success scenario:** 

1. The user clicks the button "Muuda parooli".
2. The user enters to the field "Praegune parool" the current password 
3. The user enters to the field "Uus parool" the new password (at least 8 characters long)
4. The user enters his/her password again to the "Uus parool uuesti" field.
5. The user clicks the button "Kinnita" to confirm changes

**Alternative scenario(s)**

***a) Inserted old password is wrong / field "Uus parool uuesti" field does not contain same password as "Uus parool" field***

1. The user inserts wrong password to the "Password"/"Uus parool uuesti" field.
2. The user clicks the button "Kinnita" to confirm changes
3. System detects that the "Password"/"Uus parool uuesti" field contains wrong password.
4. System notifies the user.

***b) User leaves fields "Praegune parool" , "Uus parool" and "Uus parool uuesti" empty.***

1. The user doesn't insert passwords into any of the three fields.
2. System detects that the fields are left empty.
3. System notifies the user.

**Postconditions**

1. User password will be changed in the database.
2. User will be redirected to a page that confirms successful password change.

**Related issue:** [Create a password changing option] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/issues/14)