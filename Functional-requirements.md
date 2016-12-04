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
   * The user should be able to click the "Muuda parooli" button
   * The user needs to enter the current password
   * The user needs to enter the current password twice 
   * For submitting the changes, the button "Kinnita" needs to be clicked

   [**Use case 4 - change password**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-4-~-change-password) 

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~changing-password-page)

1. **The user should be able to choose between three different languages**
   * The possible languages are Estonian, English and Russian
   * Every language is a button which has the country's flag colors on it
   * The buttons are located at the upper right of the screen
   * The possibility of changing langauge is everywhere (starting from log in page to the main work process pages)
   * By clicking the a certain language button, all possible names in the application will be changed to the chosen language

   [**Use case 5 - choosing language**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-5-~-choosing-language)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-changing-language)

1. **The user should be able to read the "Abi" page, which describes the usage options of the application**
   1. The "Abi" page contains the following information (and with the following order):
      * A 4-5 sentences long introduction - who and for what reasons have created the application 
      * Creating an account (NB! Admin's account is created by default - password chosen by the Admin): 
        * Admin being able to create an account for a Hospital Section Worker 
        * Admin being able to create an account for a Kitchen Worker
      * Step by step logging in guide for different users (5-6 sentences estimated)
      * "Options of the buttons" guide (each one has a short description next to it)
      * "Making orders/menus" detailed description 
      * "Entering a new menu" detailed description
      * "Reports" detailed description
      * "Using the chat" description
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

1. **The user should be able to print out a report or multiple reports**
   * The user should be able to click the "Prindi" button
   * The system prints out the report what is currently being observed or all the reports, which are filtered out by date
   
   [**Use case 8 - printing option**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-8-~-printing-out-report(s))

   **View** - see Functional requirement number 14

1. **The Kitchen worker should be able to create kitchen menus**
   * The menus should contain information about the foods that are served in kitchen at specific days
   * NB! The Kitchen worker, and not the application, is responsible that kitchen menus are created at least one week before the orders are made.
   
   [**Use Case 9 - creating a menu**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case--9-~-creating-a-menu)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-create-a-menu)
   
1. **The Kitchen worker should be able to delete menus and edit menus**
   * The user clicks either "Kustuta menüü" or "Muuda menüüd" button

   [**Use Case 10 - deleting, editing menus**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-10-~-deleting,-editing-menus)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-deleting-and-editing-menus)

1. **The kitchen worker should be able to see the orders of different hospital sections**
   * The user should be able to click the "Menüüd ja tellimused" button
   * On the page, where the user is directed after clicking the "Menüüd ja tellimused" button, are links of orders, named "Kõik tellimused"
   * The user should be able to click "Kõik tellimused" links, which are below different dates
   * After clicking a "Kõik tellimused" link, the user is directed to a page, where they can see the orders (meals, quantities, notes) of different hospital section 
 
   [**Use Case 11 - Being able to see orders of hospital sections**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-11-~-Being-able-to-see-orders-of-hospital-sections)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-for-orders-of-departments)

1. **The Hospital Section worker should be able to make orders of meals from the kitchen**
   * The user chooses the most wanted meal by the patients of a certain hospital section
   * The user confirms the order by clicking the button "Saada tellimus"
   * NB! The orders should be made each day before 05.00 (breakfast), 14.00 (lunch) and 18.00 (supper). Only the Hospital Section worker is responsible of the deadlines and not the application.

   [**Use Case 12 - making orders of meals**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-12-~-making-orders)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-making-orders-of-meals)

1. **The Hospital Section worker should be able to change or delete the orders of meals from the kitchen**
   * The user clicks the button "Muuda tellimust"
   * The user clicks the button "Kustuta tellimus", when changes are done

   [**Use Case 13 - changing orders of meals**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-13-~-change-order)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-change-order)

1. **The user should be able to see daily reports** 
   * The user clicks the "Raportid" button 
   * From the opened page tse user should be able to set the starting and end date
   * The user should be able to click the "Otsi" button to filter out all the reports of the selected time period 
   * The user should finally see the report(s) (menus with comments tabel and quantity of products table with the heading "Laost kuulub maha arvamiseks") of the certain time

   [**Use case 14 - examing the reports**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-14-~-examing-the-report)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-reports-page)

1. **Admin should be able to change department he/she is representing at the moment** 

   [**Use case 15 - changing department**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-15-~-changing-department)

   [**View**] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_View-~-change-department-page) 


