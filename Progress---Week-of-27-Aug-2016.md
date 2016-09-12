The first step was extracting key quotes from each interview. The quotes were extracted as saved in a single text file for analysis. Quotes were identified by searching for keywords related to
* time
* location
* people
* place
* things
* events.

The next step was to convert text into a structured data.  The data was saved in an excel spreadsheet, using a separate tab for each participant. For each of the identified quotes, the data was tagged with the following fields:
* location - mentions of specific places by street name, area
* address - the specific address of the place mention
* coordinates - the latitude and longitude of the location
* place - general descriptions of location, eg home, school, work, hospital, park
* category - What is the type of the location, is it a location, a neighborhood, road.  This would be used to determine how the representation used on the map
* events - was participant describing a significant event, eg diagnosis, birthday party
* Time
* people mentioned - eg mom, daughter, son, child
* things - items mentioned that were of significance to participant - eg roller skates, medicine

Address and coordinate were not present in the extract.  This information was obtained by using Google to identify the locations' address.  This could be found from Google Maps or from websites of organizations.  With the address identified, the next step was translating it into coordinates for use in the map.  The coordinate were found by 
1. putting the address in Google Maps to get to the area
2. the mapped was zoomed to maximum and centered on the location
3. the longitude and latitude were extracted from the address bar.  

This process was error prone and many cases ended up recording the wrong coordinates. For a single location/address it took 2-3 attempts before find the true coordinates.

For the visual the map was created using:
* Google Maps Javascript API
* jQuery
* Map Icons library for placing items on the map.

In this initial version data for 2 participants was mapped and we used a marker to indicate location.  Each of the participants was given a different color and specific symbols were used for the different places.


![](https://github.com/antitheos/antitheos.github.io/blob/master/HistoryMovesBrooklyn/screenshots/2016-08-29.jpg)
