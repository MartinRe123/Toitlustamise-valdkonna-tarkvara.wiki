1. **The user (Admin, Kitchen worker or Hospital Section worker) should be able to log in to the application**
   * The domain name of the application should be https://toit.valgahaigla.ee/
   * The user identifies himself/herself, by selecting either Admin, Kitchen worker or Hospital Section worker
   * The password will be entered to the Password field
   * The user name will be entered to the User Name field
   
   [**Use Case 1 - creating the log in page (also known as the main page)**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-1-~-creating-the-main-page)

1. **The user Admin should be able to create accounts for Kitchen workers and Hospital Section workers**
   * The admin should be able to click the button "Register" and then enter the new user name and password
   * The account's user name contains only letters and numbers and the password must be at leas 8 characters long

   [**Use Case 2 - creating the registration option to the log in page**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-2-~-creating-registration-option-to-the-main-page)   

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

   [**Use Case 3 - reading the About page**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-1-~-reading-the-About-page)

1. **The user is able to use the Chat option**
   * The chat windows has two sections (compared as 1:5):
      * larger field, where the sent and received messages are shown
      * smaller field, where the message will be typed
   * The chat window size is compared with the apllication's page size as 1:10

   [**Use Case 4 - using the Chat option**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-4-~-using-the-Chat-option)

1. **The user should be able to create menus**
   1. The menu should be a 8x4 table (8 rows, 4 columns)
   1. The menu should have the following columns: 
      * Day (Monday to Sunday)
      * Breakfast (the name of the breakfast served)
      * Lunch (the name of the lunch served)
      * Supper (the name of the supper served)
   1. The user doesn't have to enter the names of days, they are already typed in the table as default
   
   [Use Case 2 - Creating a Menu] ()

1. **The user should be able to add detailed components to a certain meal (breakfast, lunch, supper) according to a certain day**
   * There should be two columns: name (the component's name) and amount (by grams only, otherwise and exception will be thrown)
   * The user can type multiple lines of components
   * The application will calculate the whole amount of components and adisplay the number at the end of the components list 
   * The calculated sum should also be sent to the rport page (functionality number 7)
