1. **The user Admin should be able to create accounts for Kitchen workers and Hospital Section workers**
   * The admin should be able to click the button "Loo kasutaja" and then enter the new username and password
   * The username contains only letters and numbers and the password must be at leas 8 characters long

   [**Use Case 1 - registering an account**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-1-~-creating-registration-option)   

   [**View - creating an account**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-creating-an-account)

1. **The user (Admin, Kitchen worker or Hospital Section worker) should be able to log in to the application**
   * The domain name of the application should be https://toit.valgahaigla.ee/
   * The user identifies himself/herself, by selecting either Admin, Kitchen worker or Hospital Section worker
   * The username will be entered to the "Kasutajanimi"field
   * The password will be entered to the "Parool" field
   
   [**Use Case 2 - logging in to the application**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-2-~-logging-in-to-the-application)

   [**View - logging in**] ()

1. **The user should be able to restore password if it has been forgotten or got lost for some reason**
   * The user should be able to: 
     * click "Unustasin parooli" button to be able to enter their e-mail
     * enter their e-mail to the "E-mail" field
   * The application should send an e-mail with a randomly generated new password

   [**Use case 3 - restore password**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-3-~-restore-password)

   [**View - restore password**] ()

1. **The user should be a able to change password**
   * The user needs to enter the current password and a new password
   * For submitting the changes, the button "Kinnita" needs to be clicked

   [**Use case 4 - change password**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-4-~-change-password) 

   [**View - change password**] ()

1. **The user should be able to choose between three different languages**
   * The possible languages are Estonian, English and Russian
   * Every language is a button which has the country's flag colors on it
   * The buttons are located at the upper right of the screen
   * The possibility of changing langauge is everywhere (from log in page to the main work process pages)
   * By clicking the a certain language button, all possible names in the application will be changed to the chosen language

   [**Use case 5 - choosing language**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-5-~-choosing-language)

   [**View - choosing language**] ()

1. **The user should be able to read the "About" page, which describes the usage options of the application**
   1. The "About" page contains the following information (and with the following order):
      * A 4-5 sentences long introduction - who and for what reasons have created the application 
      * Creating an account (Admin's account is created by default - password chosen by the Admin): 
        * Admin creating an account for a Hospital Section Worker 
        * Admin creating an account for a Kitchen Worker
      * Step by step logging in guide for different users (5-6 sentences estimated)
      * "Options of the buttons" guide (each one has a short description next to it)
        * Admin button 
        * "Create a menu" button
        * "All menus" button 
        * "Reports" button
        * "Chat" button
        * About button 
      * "Creating a menu" detailed description (includes "Saving a menu" description _ the saving option is seen only by being on the " Creating a menu" page and previously the user has clicked "Create a menu"
      * "Reports" detailed description
      * "Using the chat" detailed description
      * Possible exceptions/errors and finding the solution

   [**Use Case 6 - reading the About page**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-6-~-reading-the-About-page)

   [**View - "Abi" page**] ()

1. **The user is able to use the Chat option**
   * The chat windows has two sections (compared as 1:5):
      * larger field, where the sent and received messages are shown
      * smaller field, where the message will be typed
   * The chat window size is compared with the apllication's page size as 1:10

   [**Use Case 7 - using the Chat option**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-7-~-using-the-Chat-option)

   [**View - chat window**] ()

1. **The user should be able to create menus**
   1. The menu should be a 8x4 table (8 rows, 4 columns)
   1. The menu should have the following columns: 
      * Day (Monday to Sunday)
      * Breakfast (the name of the breakfast served)
      * Lunch (the name of the lunch served)
      * Supper (the name of the supper served)
   1. The user doesn't have to enter the names of days, they are already typed in the table as default
   1. At the bottom of the menu's table the user chooses the starting date of the menu and the end date
   
   [**Use Case 5 - creating a Menu**] ()

1. **The user should be able to add detailed components to a certain meal (breakfast, lunch, supper) according to a certain day**
   * There should be two columns: name (the component's name) and amount (by grams only, otherwise and exception will be thrown)
   * The user can type multiple lines of components
   * The application will calculate the whole amount of components and adisplay the number at the end of the components list 
   * The calculated sum should also be sent to the report page (functionality number ???)

   [**Use Case 6 - adding components to the Menu meals**] ()

1. The application should get the number of patients from [ESTER] () for calculating the whole amount of meals of a certain day
   * The application processes through all the patients data from ESTER and if the patient is marked at the hospital today (the date of the today's day matches) then a patient will be counted as +1 to the menu page first section
     * Next the application processes the ESTER's data to find out what kind of meal the patient needs:
       * If the patient is male and no  special needs, then +1 to "TAVA M" box
       * If the patient is female and no special needs, then +1 to "Tava N" box
       * If the patient is male and has special needs, then +1 to one of the following according to ESTER's data:
         * "SUHKRU V M" - String "suhkruvaba" at ESTER's data
         * "PÜR M" - String "püreeritud" at ESTER's data 
         * "2800 CAL" - String "2800 kalorit" at ESTER's data
       * If the patient is female and has special needs, then +1 to one of the following according to ESTER's data:
         * "SUHKRU V N" - String "suhkruvaba" at ESTER's data
         * "PÜR N" - String "püreeritud" at ESTER's data 
         * "2800 CAL" - String "2800 kalorit" at ESTER's data

1. The user should be able to see daily reports 
   * The reports sorted by the hospital sections:
     *
