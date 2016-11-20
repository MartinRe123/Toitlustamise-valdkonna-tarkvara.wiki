## Kaardirakendus regilaulude andmebaasile

### Code review

We pulled the code from the source code repository, built it and analyzed the source code. Listed the bugs and other we found.
* ...
* ....
* .....


### Installation test

We listed the problems we faced when installing the project and proposed solutions to ease the installation.
* In the **Build Guidelines** there is information about **Windows 10 Pro, Enterprise and Education** and **Windows 7 64-bit and upwards**, but not for Windows 10 Home Edition. When installing DOCKER with Windows 10 Home Edition, the Docker Toolbox is needed, like in guides for **Windows 7 64-bit and upwards**. For everyone it is not very intuitive to use guides for **Windows 7 64-bit and upwards**, when using Windows 10 (any edition).
   * **Solution:** add Windows 10 Home Edition to guides for **Windows 7 64-bit and upwards**
* Using screenshots for illustrating the installation and build would be nice.

### Acceptance test

We read the requirements of the project and checked the functionality of the application. 
* The button **Kuva kaardil**  (according to _Use Case UC-1: Generating and viewing the map_) is actually **Näita kaardil** in the application.
* The letters 'õ', 'ä', 'ö', 'ü are shown as 
http://www.folklore.ee/regilaul/andmebaas/ 
* .....