## Kaardirakendus regilaulude andmebaasile

### Code review

We pulled the code from the source code repository, built it and analyzed the source code. Listed the bugs and other we found.
* Design issue: 
   * apparently some encoding problem, doesn't show the letters 'õ', 'ä', 'ö', 'ü' properly in the search page and result page, but no problems in the map view. When using [http://www.folklore.ee/regilaul/andmebaas](http://www.folklore.ee/regilaul/andmebaas/) there is no problem.
  * when the button “Salvesta kaart” is clicked at the map page, then a ZIP-file will be downloaded, where is .csv-file and there occurs the same problem.


### Installation test

We listed the problems we faced when installing the project and proposed solutions to ease the installation.
* In the **Build Guidelines** there is information about **Windows 10 Pro, Enterprise and Education** and **Windows 7 64-bit and upwards**, but not for Windows 10 Home Edition. When installing DOCKER with Windows 10 Home Edition, the Docker Toolbox is needed, like in guides for **Windows 7 64-bit and upwards**. For everyone it is not very intuitive to use guides for **Windows 7 64-bit and upwards**, when using Windows 10 (any edition).
   * **Solution:** add Windows 10 Home Edition to guides for **Windows 7 64-bit and upwards**
* Using screenshots for illustrating the installation and build would be nice.

### Acceptance test

We read the requirements of the project and checked the functionality of the application. 
* The button **Kuva kaardil**  (according to _Use Case UC-1: Generating and viewing the map_) is actually **Näita kaardil** in the application.
* For example, if I chose map for Saaremaa, it shows data for some other parishes too that are not located in Saaremaa [Screenshot 1](http://puu.sh/sorga/bbf51efe8b.png) 
* Functionality for presenting the search results on a map in its default percent view is present, but we doesn't understand what it is showing exactly right now. At the moment **Näita protsentidena** is under the button **Zhanri kohta**, that’s clear, but it calculates percent wrong. Legend is understandable (not percents, but in scale 0 to 1). The most of parishes in the selected county is showed as 1, which is not understandable. [Screenshot 2](http://puu.sh/sorUM/f139879fec.png)
* No information about button **Zhanri kohta**. What it actually should be?
* The UI mockups are not up to date right now.