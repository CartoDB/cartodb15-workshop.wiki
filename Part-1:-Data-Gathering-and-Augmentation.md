## Airbnb Insights: Data Gathering and Augmentation
Main page: http://bit.ly/cdb15techworkshop  

First we will gather all the data, zipped up and import it as a map.  

### Data sets we will need:
1. AirBnB Locations in New York City [http://insideairbnb.com/get-the-data.html](http://insideairbnb.com/get-the-data.html)
2. New York Subway Stations (CartoDB data library)
3. New York Subway Lines (CartoDB data library)
4. POI: High Line, Top of the Rock, World Trade Center (Hand-placed points)

#### Task 1: Download the data
To make it easy , we've zipped all the datasets are here:  
[Get the data] (https://github.com/CartoDB/cartodb15-workshop/blob/master/data/cartodb15airbnbdata.zip?raw=true)

#### Task 2: Import the data and make a map 
 
Download the file above. Drag the zipped file to the maps view make a map from the zipped files.   
#### Task 3: Make the data and map public  
We want each dataset to look like this:
 ![upload](https://raw.githubusercontent.com/CartoDB/cartodb15-workshop/master/img/finalPrivacy.png)  
1. Switch to the Datasets view and Click on the layer in the Datasets view on the 'private'.  
2. Now switch to the Maps view and make the map public. 

#### Task 4: Augment the data  
We added a few bits of data to get the distance from the subway
#####Add Columns to make room for subway distance and URL
    
    ALTER TABLE airbnb_listings
    ADD COLUMN distance_to_closest_subway_station numeric;

    ALTER TABLE airbnb_listings
    ADD COLUMN url text;

#####Set the distance to subway station
Dividing by 1609 converts from meters to miles
    
    UPDATE airbnb_listings SET distance_to_closest_subway_station = (
    SELECT st_distance(airbnb_listings.the_geom::geography, nycstations.the_geom::geography)/1609 AS distance_to_closest_subway_station
    FROM nycstations
    ORDER BY airbnb_listings.the_geom <#> nycstations.the_geom LIMIT 1  
#####Add the URL of the listing  

    UPDATE airbnb_listings SET url = CONCAT('https://www.airbnb.com/rooms/', id)

####Task 5: Add Pop-Up  
Open Map view and activate the AirBnB layer, then click on a dot. 

It calls up a popup with an active dialog to turn on info. 

Open up the side panel and 
add the URL, Price, Neighbourhood


####Task 6: Explore the data a little to get to know it
Open up filter dialog and try filtering by a few columns and see what you discover. 

Open up the Filter tray and select the price column and filter by under and over $1000. This is fun
