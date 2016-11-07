_There are automated tests present. The tests verify application's core functionality. The tests must cover at least two core use cases. The tests are created in a reproducible way, most likely in a form of a build script. The tests can be run with minimal additional effort._


Automated tests can be run with Selenium IDE. Tests are located in /tests directory.

Tests cover use cases:
* Creating a menu - [Use case 9] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case--9-~-creating-a-menu)
* Making orders - [Use case 12] (https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Use-Case-12-~-making-orders)

Tests only work in localhost, guide on how to run in localhost can be found [here](https://github.com/MartinRe123/Toitlustamise-valdkonna-tarkvara/wiki/_Build-process-and-deployment).

For first test it is mandatory that user has not logged in on localhost.  For second test user has to be logged in. User will also remain logged in after first test, therefore second test can be run after first test. Also it is needed that the first test has been run before running the second test.

To reproduce the tests it is needed to delete the existing menu and order.
* Select the date (2017-01-30) 
* Select "kustuta tellimus".
* Select "Sobib".
* Log out on "Logi välja".
* Log in as administrator (password is the same).
* Select "Menüüd ja tellimused".
* Select "Köögi menüüd" under the 2017-01-30 date.
* Select "Kustuta menüü" and click "Sobib".
* Log out 

