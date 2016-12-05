To deploy the application we used XAMPP software.

## Installing the XAMPP:
1. Download XAMPP from [https://www.apachefriends.org/index.html](https://www.apachefriends.org/index.html)
2. Install atleast Apache,MySQL server modules and phpMyAdmin Program Languages like shown below:

![](https://i.gyazo.com/cccd1f0234dd284f8810eb11af9a605f.png)

## Cloning the project to a temporary directory:
1. Open cmd
2. Move to temporary directory
3. Clone the repository `git clone https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara.git`

###Or if you already have the project:
1. Open cmd
2. Go to the project directory
3. Update the code with `git pull`


## Moving the files into the XAMPP directory:
1. Run the XAMPP control panel and select explorer
![](https://i.gyazo.com/64bc0f4c5cec3360978de3d5ae4a3261.png)
2. Open htdocs directory and delete everything inside it
3. Move all the files from the Web application directory, which is in temporary directory that was created before, into the htdocs directory. It should look like this : 
  
![](https://i.gyazo.com/4d7cf7e3907eec575845e95f0f5cab98.png)

## Setting up the database and running the application:
* Start Apache(1) and MySQL modules(2) in the XAMPP control panel. Wait for the modules to load.
   * If the default XAMPP ports are already taken, change them to something else.
* Select Admin(3) action from MySQL, it should open in a new tab in your browser.
![](https://i.gyazo.com/f10cad8c30f3617d92cd0b68cac48a59.png)
* Select Andmebaasid/Databases(1). If there is already andmebaas named "test" present, then you have to delete it.
* Create a new Database named ‘test’(2,3). 
* The database named test should appear in the list below. Open it.
* Open the SQL (4)

![](https://i.gyazo.com/28585b6c6ef75f12711eb9383758926d.png)

* Into the SQL copy and paste(1) the code that can be found here [http://pastebin.com/gZCSmTk4](http://pastebin.com/gZCSmTk4). Then press Mine/Go(2). Previous SQL codes can be found at the bottom of this wiki page.


![](https://i.gyazo.com/2b26bd634ae32512fee1e72faff7acd2.png)

* Open new tab in your browser and go to the url `localhost`. It opens the application.


**For testing we have following users created (password and username are the same):**
* administraator
* kokktest
* osakond1
* osakond2
* osakond3


We also have a live demo [https://valgahaiglacatering.herokuapp.com/](https://valgahaiglacatering.herokuapp.com/)




## Previous SQL codes:
Iteration 2: [http://pastebin.com/DuqNgKbW](http://pastebin.com/DuqNgKbW)
Iteration 3: [http://pastebin.com/iBSeJgPH](http://pastebin.com/iBSeJgPH)


