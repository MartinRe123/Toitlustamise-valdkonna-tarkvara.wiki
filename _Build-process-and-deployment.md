To deploy the application we used XAMPP software.

## Installing the XAMPP:
1. Download XAMPP from [https://www.apachefriends.org/index.html](https://www.apachefriends.org/index.html)
2. Install atleast Apache,MySQL server modules and phpMyAdmin Program Languages like shown below:

![](https://i.gyazo.com/cccd1f0234dd284f8810eb11af9a605f.png)

## Cloning the project to a temporary directory:
1. Open cmd
2. Move to temporary directory
3. Clone the repository `git clone https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara.git`

## Moving the files into the XAMPP directory:
1. Run the XAMPP control panel and select explorer
![](https://i.gyazo.com/64bc0f4c5cec3360978de3d5ae4a3261.png)
2. Open htdocs directory and delete everything inside it
3. Move all the files from the Web application directory, which is in temporary directory that was created before, into the htdocs directory. It should look like this : 
  
![](https://i.gyazo.com/4d7cf7e3907eec575845e95f0f5cab98.png)

## Setting up the database and running the application:
* Start Apache(1) and MySQL modules(2) in the XAMPP control panel. Wait for the modules to load.
* Select Admin(3) action from MySQL, it should open in a new tab in your browser.
![](https://i.gyazo.com/f10cad8c30f3617d92cd0b68cac48a59.png)
* Select Andmebaasid/Databases(1) and create a new Database named ‘test’(2,3)
* The database named test should appear in the list below. Open it.
* Open the SQL (4)

![](https://i.gyazo.com/28585b6c6ef75f12711eb9383758926d.png)

* Into the SQL copy and paste(1) the code that is at the bottom of this page. Then press Mine/Go(2)

![](https://i.gyazo.com/2b26bd634ae32512fee1e72faff7acd2.png)

* Open new tab in your browser and go to the url ‘localhost’. It should open the application.

![](https://i.gyazo.com/a1b0cb45025ac58153d233a0e60e0da1.png)


**Administrator username and password are both testtest**

We also have a live demo `http://valgahaiglacatering.rf.gd/`


## SQL code:
`_SET SQL_MODE="NO_AUTO_VALUE_ON_ZERO";_`
`_SET time_zone = "+00:00";_`


`_/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;_`
`_/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;_`
`_/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;_`
`_/*!40101 SET NAMES utf8 */;_`

`_CREATE TABLE IF NOT EXISTS `kitchen_menu` (_`
  `_`date` date NOT NULL,_`
  `_`breakfast` varchar(1000) CHARACTER SET utf8 NOT NULL,_`
  `_`lunch` varchar(1000) CHARACTER SET utf8 NOT NULL,_`
  `_`supper` varchar(1000) CHARACTER SET utf8 NOT NULL,_`
  `_`breakfast_info` varchar(1000) CHARACTER SET utf8 NOT NULL,_`
  `_`lunch_info` varchar(1000) CHARACTER SET utf8 NOT NULL,_`
  `_`supper_info` varchar(1000) CHARACTER SET utf8 NOT NULL,_`
  `_`worker_name` varchar(50) CHARACTER SET utf8 NOT NULL,_`
  `_PRIMARY KEY (`date`)_`
`_) ENGINE=MyISAM DEFAULT CHARSET=latin1;_`


`_INSERT INTO `kitchen_menu` (`date`, `breakfast`, `lunch`, `supper`, `breakfast_info`, `lunch_info`, `supper_info`, `worker_name`) VALUES_`
`_('2016-10-12', 'Mannapuder;Võileib;Piimasupp', 'Kartul ja hakklihakaste;Kapsahautis;', 'Võileib;Hakklihasupp;', '150g mannat, veel mingisugusei asju väga mitu grammi jne...;üks viil musta leiba, 10g võid, 20g keeduvorsti;250ml piima, 100g makarone', '150g kartulit, 75g hakkliha, 100ml piima, jne...;120g kapsast, 50g hakkliha, jne...;', 'üks viil musta leiba, 10g võid, 20g keeduvorsti;60g hakkliha, 200ml vett, jne...;', 'Kitchen1'),_`
`_('2016-10-13', 'Mannapuder;Võileib;Piimasupp', 'Kartul ja hakklihakaste;Kapsahautis;', 'Võileib;Hakklihasupp;', '150g mannat, veel mingisugusei asju väga mitu grammi jne...;üks viil musta leiba, 10g võid, 20g keeduvorsti;250ml piima, 100g makarone', '150g kartulit, 75g hakkliha, 100ml piima, jne...;120g kapsast, 50g hakkliha, jne...;', 'üks viil musta leiba, 10g võid, 20g keeduvorsti;60g hakkliha, 200ml vett, jne...;', 'Kitchen1'),_`
`_('2016-10-14', 'Mannapuder;Võileib;Piimasupp', 'Kartul ja hakklihakaste;Kapsahautis;', 'Võileib;Hakklihasupp;', '150g mannat, veel mingisugusei asju väga mitu grammi jne...;üks viil musta leiba, 10g võid, 20g keeduvorsti;250ml piima, 100g makarone', '150g kartulit, 75g hakkliha, 100ml piima, jne...;120g kapsast, 50g hakkliha, jne...;', 'üks viil musta leiba, 10g võid, 20g keeduvorsti;60g hakkliha, 200ml vett, jne...;', 'Kitchen1'),_`
`_('2016-10-15', 'Mannapuder;Võileib;Piimasupp', 'Kartul ja hakklihakaste;Kapsahautis;', 'Võileib;Hakklihasupp;', '150g mannat, veel mingisugusei asju väga mitu grammi jne...;üks viil musta leiba, 10g võid, 20g keeduvorsti;250ml piima, 100g makarone', '150g kartulit, 75g hakkliha, 100ml piima, jne...;120g kapsast, 50g hakkliha, jne...;', 'üks viil musta leiba, 10g võid, 20g keeduvorsti;60g hakkliha, 200ml vett, jne...;', 'Kitchen1');_`

`_CREATE TABLE IF NOT EXISTS `order` (_`
  `_`id` int(11) NOT NULL AUTO_INCREMENT,_`
  `_`date` date NOT NULL,_`
  `_`breakfast` varchar(100) NOT NULL,_`
  `_`lunch` varchar(100) NOT NULL,_`
  `_`supper` varchar(100) NOT NULL,_`
  `_PRIMARY KEY (`id`),_`
  `_UNIQUE KEY `date` (`date`)_`
`_) ENGINE=MyISAM DEFAULT CHARSET=latin1 AUTO_INCREMENT=1 ;_`


`_CREATE TABLE IF NOT EXISTS `section_menu` (_`
  `_`date` date NOT NULL,_`
  `_`breakfast` varchar(100) NOT NULL,_`
  `_`lunch` varchar(100) NOT NULL,_`
  `_`supper` varchar(100) NOT NULL,_`
  `_`username` varchar(100) NOT NULL,_`
  `_PRIMARY KEY (`date`)_`
`_) ENGINE=MyISAM DEFAULT CHARSET=latin1;_`


`_INSERT INTO `section_menu` (`date`, `breakfast`, `lunch`, `supper`, `username`) VALUES_`
`_('2016-10-11', 'Piimasupp', 'Kapsahautis', 'Hakklihasupp', 'testtest');_`


`_CREATE TABLE IF NOT EXISTS `user` (_`
  `_`username` varchar(20) CHARACTER SET utf8 NOT NULL,_`
  `_`email` varchar(40) CHARACTER SET utf8 NOT NULL,_`
  `_`password` varchar(40) CHARACTER SET utf8 NOT NULL,_`
  `_`role` varchar(20) CHARACTER SET utf8 NOT NULL COMMENT 'Admin, kitchen or hospital section worker',_`
  `_PRIMARY KEY (`username`),_`
  `_UNIQUE KEY `email` (`email`)_`
`_) ENGINE=MyISAM DEFAULT CHARSET=latin1;_`


`_INSERT INTO `user` (`username`, `email`, `password`, `role`) VALUES_`
`_('testtest', 'test@test.test', '05a671c66aefea124cc08b76ea6d30bb', 'admin');_`

`_/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;_`
`_/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;_`
`_/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;_`
