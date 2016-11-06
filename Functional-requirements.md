1. **The user Admin should be able to create accounts for Kitchen workers and Hospital Section workers**
   * The Admin should be able to click the button "Registreerimine" and then fill in the necessary fields
   * The Admin should be able to choose the role of the user and if the user is Hospital Section, then Admin should be        able to type the name of the section
   * The username contains only letters and numbers
   * The password must be at least 8 characters long

   [**Use Case 1 - registering an account**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-1-~-registering-an-account)   

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-registering-account)

1. **The user (Admin, Kitchen worker or Hospital Section worker) should be able to log in to the application**
   * The domain name of the application should be https://toit.valgahaigla.ee/
   * The username will be entered to the "Kasutajanimi"field
   * The password will be entered to the "Parool" field
   * The user confirms their username and password by clicking the "Logi sisse" button
   
   [**Use Case 2 - logging in to the application**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-2-~-logging-in-to-the-application)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-logging-in-page)


1. **The user should be able to restore password if it has been forgotten or got lost for some reason**
   * The user should be able to: 
     * click "Unustasin parooli" button to be able to enter their e-mail
     * enter their e-mail to the "E-mail" field
     * click "Saada uus parool" button to receive a new password
   * The application should send an e-mail with a randomly generated new password

   [**Use case 3 - restore password**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-3-~-restore-password)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-forgot-password)

1. **The user should be a able to change password**
   * The user needs to enter the current password and a new password
   * For submitting the changes, the button "Kinnita" needs to be clicked

   [**Use case 4 - change password**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-4-~-change-password) 

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~changing-password-page)

1. **The user should be able to choose between three different languages**
   * The possible languages are Estonian, English and Russian
   * Every language is a button which has the country's flag colors on it
   * The buttons are located at the upper right of the screen
   * The possibility of changing langauge is everywhere (from log in page to the main work process pages)
   * By clicking the a certain language button, all possible names in the application will be changed to the chosen language

   [**Use case 5 - choosing language**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-5-~-choosing-language)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-changing-language)

1. **The user should be able to read the "Abi" page, which describes the usage options of the application**
   1. The "Abi" page contains the following information (and with the following order):
      * A 4-5 sentences long introduction - who and for what reasons have created the application 
      * Creating an account (Admin's account is created by default - password chosen by the Admin): 
        * Admin creating an account for a Hospital Section Worker 
        * Admin creating an account for a Kitchen Worker
      * Step by step logging in guide for different users (5-6 sentences estimated)
      * "Options of the buttons" guide (each one has a short description next to it)
      * "Creating a menu" detailed description 
      * "Reports" detailed description
      * "Using the chat" detailed description
      * Possible exceptions/errors and finding solutions

   [**Use Case 6 - reading the About page**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-6-~-reading-the-About-page)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-help-page)

1. **The user is able to use the Chat option**
   * The chat windows has two sections (compared as 1:5):
      * larger field, where the sent and received messages are shown
      * smaller field, where the message will be typed
   * The chat window size is compared with the apllication's page size as 1:10

   [**Use Case 7 - using the Chat option**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-7-~-using-the-Chat-option)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-chat-page)

1. **The application should get the number of patients and special specifications if the patients (needs pured meal, is diabetic) from [ESTER] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_What-is-ESTER%3F) for calculating the whole amount of meals of a certain day**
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
   
   [**Use case 8 - making automated calculations from ESTER**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case--8-~-making-automated-calculations-from-ESTER)

   **NB!** View cannot be provided for this functionality.

1. **The Kitchen worker should be able to create kitchen menus**
   * The menus should contain information about the foods that are served in kitchen at specific days
   
   [**Use Case 9 - creating a menu**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case--9-~-creating-a-menu)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-create-a-menu)
   
1. **The Kitchen worker should be able to delete menus and edit menus**
   * The user clicks either "Kustuta menüü" or "Muuda menüüd" button

   [**Use Case 10 - deleting, editing menus**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-10-~-deleting,-editing-menus)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-deleting-and-editing-menus)

1. **The Kitchen workers should be able to add detailed components to a certain meal (breakfast, lunch, supper) according to a certain day**
   * There should be two columns: name (the component's name) and amount (by grams only, otherwise and exception will be thrown)
   * The user can type multiple lines of components
   * The application will calculate the whole amount of components and adisplay the number at the end of the components list 
   * The calculated sum should also be sent to the report page (see functionality number 15)

   [**Use Case 11 - adding components to the menu meals**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-11-~-adding-detailed-components-to-the-menu-meals)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-adding-detailed-components-to-a-certain-meal)

1. **The Hospital Section worker should be able to make orders of meals from the kitchen**
   * The user chooses the most wanted meal by the patients of a certain hospital section
   * The user confirms the order by clicking the button "Saada tellimus"

   [**Use Case 12 - making orders of meals**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-12-~-making-orders)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-making-orders-of-meals)

1. **The Hospital Section worker should be able to change the orders of meals from the kitchen**
   * The user clicks the button "Muuda tellimust"
   * The user clicks the button "Saada tellimus", when changes are done

   [**Use Case 13 - changing orders of meals**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-13-~-change-order)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-change-order)

1. **The Hospital Section worker should be able to add comments to the order**
   * The user click the Button "Täpsusta tellimust"
   * The user should be able to write in free form some exceptions of the meals (for example a patient has some special needs, that it's impossible to specify by using the application's options)

   [**Use Case 14 - adding comments to orders of meals**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-14-~-adding-comments-to-the-order)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-add-comments-to-the-order)

1. **The user should be able to see daily reports** 
   * The user opens the "Raportid" section and is able to see the reports (menus, diets, quantity of products) of a certain time

   [**Use case 15 - examing the reports**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-15-~-seeing-the-report)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-reports-page) 

1. **The user should be able to filter out older menus with diets**
   * The user opens the "Arhiiv" section
   * The user sets the options to needed interval

   [**Use case 16 - filtering out certain time interval menus with diets**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-16-~-filtering-menus)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-archive-page)
