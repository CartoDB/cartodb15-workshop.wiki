## Airbnb Insights: Cartographic Design

Let's take a look at the map that Jeff added the data to

### Overview
1. Choose a basemap
2. Position the map at our opening zoom of 12
3. Design the subway lines, subway stops, Airbnb listings, label points of interest and the neighborhoods
4. Publish the map

#### Task 1: Basemap
Before we begin designing the layers, let's turn them all off and take a look at the basemaps that are available to use.
- CartoDB comes with a set of default basemaps to use in your projects. These maps have been designed specifically to have thematic information overlaid. 
- There are a few different versions of each one - one version will sandwich your information in between the base layer and the labeling layer, the other option places labels below, and the third option is an option with no labels. For this project, we'll use Positron Light.  

#### Task 2: Order and rename layers:
- neighborhoods
- nyc points of interest
- subway stations
- subway lines
- airbnb listings  
__Note: we aren't changing the table name, just the name of the layer in the map view__

#### Task 3: Subway Lines  
We'll start with the design for the NYC subway lines.  

**Attributes**
- Let's take a look at the attributes we have in the dataset
- We'll use the field `route_id` to color each subway line uniquely
![data](http://i.imgur.com/x4XJIKB.png)  

**Default Symbology**  
- In map view, let's start by using the **Category Wizard** to color the lines
	+ this is an ok start but there are a few things that aren't right and that we can fix
		+ first, the Wizard hasn't caught all of the different values that are in the data
		+ second, the colors are not typical subway line colors
![default symbols](http://i.imgur.com/nU5xlfn.png)  

**Colors**  
- when designing a map with features that people are used to seeing (like NYC subway routes) it is best practice 	  to use established colors and symbols that people are familiar with. There are definitely exceptions to this, but for the most part, following established best practices is a good idea.  
	+ luckily for us, the MTA publishes all of the colors they use on [their website](http://web.mta.info/developers/resources/line_colors.htm)
![subway colors](http://i.imgur.com/Kvxip4h.png)

**Customize the defaults: Subway Lines**

- since there are multiple lines that are represented using the same color, we can write our CartoCSS in a way where all lines that belong together are applied the same coloring using CartoCSS selectors.
- let's start by writing out the CartoCSS for the lines `A,C,E` that all have the same color of  `#0039A6` and assign everything a `line-width: 1.2`  

```
#nyc_routes {

	line-width: 1.2;

	[route_id='A'],
	[route_id='C'],
	[route_id='E'] {
		line-color: #0039A6;
	}
}
```
- click Apply to see the changes
- next, let's do this for all of the remaining lines, you can copy and paste the CartoCSS below

```
#nyc_routes {

	line-width: 1.2;

	[route_id='A'],
	[route_id='C'],
	[route_id='E'] {
		line-color: #0039A6;
	}

	[route_id='B'],
	[route_id='D'],
	[route_id='F'],
	[route_id='M'] {
		line-color: #FF6319;
	}

	[route_id='G']{
		line-color: #6CBE45;
	}

	[route_id='J'],
	[route_id='Z'] {
		line-color: #996633;
	}

	[route_id='L']{
		line-color: #6CBE45;
	}

	[route_id='N'],
	[route_id='Q'],
	[route_id='R'] {
		line-color: #FCCC0A;
	}

	[route_id='S'] {
		line-color: #808183;
	}

	[route_id='1'],
	[route_id='2'],
	[route_id='3'] {
		line-color: #EE352E;
	}

	[route_id='4'],
	[route_id='5'],
	[route_id='6'] {
		line-color: #00933C;
	}

	[route_id='7'] {
		line-color: #B933AD;
	}
}
```
- we'll make one more modification so our subway lines increase their width as we zoom into the map
```
#nyc_routes {

	line-width: 1.2;
	[zoom>=13] {line-width: 2.2;}
	
	....
}
```

#### Task 4: Subway Stops  
Next, we'll symbolize the subway stops  

**Attributes**
- We'll symbolize everything in this layer equally so the attributes aren't especially important 

**Default Symbology**  
- For this layer, we'll use the Simple symbol option
![subway stops](http://i.imgur.com/LSCnDsT.png)

- Let's make a couple of modifications to the default symbols. We don't want the subway stops to be super prominent on the map so we'll push them to the background by giving them a `marker-width: 4` with a white (`#FFFFFF`) fill, a `line-width: 0.5` that is black (`#000000`).
	+ this can be done directly from the Wizard editor or alternatively, you can click on the `CSS` tab and make the modifications there:
	
```
#nycstations {
	marker-fill-opacity: 0.9;
	marker-line-color: #000000;
  	marker-line-width: 0.5;
  	marker-line-opacity: 1;
  	marker-placement: point;
  	marker-type: ellipse;
  	marker-width: 4;
  	marker-fill: #FFFFFF;
  	marker-allow-overlap: true;
}
```
![subway stops designed](http://i.imgur.com/JDwqoW4.png)

#### Task 5: Airbnb Listings  
When the map opens, we don't want the 30K+ listings to take over the entire map but we do want to display all of them in a way where they don't distract from the other features on the map.

![airbnb default](http://i.imgur.com/0l0YAbw.png)

**Attributes**
- Similar to what we did with the subway stops, we'll symbolize everything in this layer equally so the attributes aren't especially important. When we work on filtering, we'll assign some specific symbology to the results.  

**Default Symbology**  
- For this layer, we'll use the Simple symbol option with some modifications
- Let's make a couple of modifications to the default symbols:
	+ decrease the size of the points to `marker-width: 4`
	+ we'll set the `marker-fill: #B7B7B7` (which is a light gray)
	+ and change the line properties to have a `line-width: 0.5`
- This can be done directly from the Wizard editor or alternatively, you can click on the `CSS` tab and make the modifications there: 

```
#airbnb_listings {
   marker-width: 4;
   marker-fill: #B7B7B7;
   marker-fill-opacity: 0.9;
   marker-line-color: #FFF;
   marker-line-width: 0.5;
   marker-line-opacity: 0.8;
   marker-placement: point;
   marker-type: ellipse;
   marker-allow-overlap: true;
}
```
![airbnb points designed](http://i.imgur.com/vVspX4Y.png)

#### Task 6: Points of Interest  
Next, we'll symbolize and label the three places Carla wants to visit: High Line, Top of the Rock, and the World Trade Center

![poi default](http://i.imgur.com/0Eon79X.png)

**Attributes**
- Similar to the other two point layers in the map, we'll use the same symbol for all of the points of interest. To label them, we'll use the attribute `name`

![poi attributes](http://i.imgur.com/EadCWwj.png)

**Default Symbology**  
There are a lot of point features on this map so we don't want to use another point symbol to represent these three locations. Instead, we'll use a marker symbol from the CartoDB marker library.

- From the Simple marker Wizard, click the text for `IMG` next to the orange color chip

![image marker](http://i.imgur.com/Ew4j5Bz.png)

- For the final map we chose a pin marker (map44). To assign it to the points of interest, highlight your selected marker, and click the option to SET IMAGE

![pin marker](http://i.imgur.com/nLI2an7.png)

**Labels**
- In the Wizard, scroll down to the set labeling properties
- We'll choose the attribute `name` for Label Text and keep the other default properties (we'll modify them in the CartoCSS)

![defaults](http://i.imgur.com/R63Xu9o.png)

**Customize the Defaults!**  
Next, we'll make some changes to the defaults for both the marker symbols and their labels. 

To color the marker symbols:
- To make the changes, open the CartoCSS editor
- By default, the pin markers are orange. Since they are .svgs, we can change their color. 
 	+ the subway lines are already colorful, but after some trial and error, we decided to color the pins a dark purple.
 	+ to change the color of the markers, set `marker-fill: #41006D;`
 	+ click Apply to see the changes
 
Next, we'll make some modifications to the default labeling so they stand out a little more against the already busy background by modifying/adding the following:

```
text-face-name: 'Open Sans Bold';
text-dy: -12;
text-dx: -2;
text-wrap-width: 50;
```
- This being the final CartoCSS for the labels
```
#nyc_points_of_interest::labels {
  text-name: [name];
  text-face-name: 'Open Sans Bold';
  text-size: 10;
  text-label-position-tolerance: 0;
  text-fill: #000;
  text-halo-fill: #FFF;
  text-halo-radius: 1;
  text-dy: -12;
  text-dx: -2;
  text-allow-overlap: true;
  text-placement: point;
  text-placement-type: dummy;
  text-wrap-width: 50;
}
```
![poi labeled](http://i.imgur.com/PJgIdAr.png)

#### Task 7: Neighborhood Labels   
And finally, we'll label the 5 neighborhoods that Carla wants to stay in using the `neighborhoods` layer.

- The neighborhoods are polygons but since we are using them for labels, we won't have a fill or outline on them
- Also, to not overload the map with labels that won't help in the decision making process, we'll only label Carla's 5 preferred neighborhoods

**Symbology and Labeling**

- In the Wizard, we'll turn on default labeling using the attribute `neighbourhood`
- Next, open the CartoCSS tray and remove the first block of styling which will remove the fill and lines from the neighborhoods

![default neighborhoods](http://i.imgur.com/wHfLfDe.png)

**Customize the Defaults: Labels**

- Since Carla is only interested in finding places that are in 6 NYC neighborhoods, we'll only label those ones and not the others
- This is done in the CartoCSS like this:
```
#neighbourhoods {

    [neighbourhood='Chelsea'],
    [neighbourhood='West Village'],
    [neighbourhood='Greenpoint'],
    [neighbourhood='Williamsburg'],
    [neighbourhood='Brooklyn Heights'],
    [neighbourhood='Red Hook'] {
    
    {label styles and properties go here}
    
    }
```
- We'll change some properties for the default labels:

```
#neighbourhoods {

    [neighbourhood='Chelsea'],
    [neighbourhood='West Village'],
    [neighbourhood='Greenpoint'],
    [neighbourhood='Williamsburg'],
    [neighbourhood='Brooklyn Heights'],
    [neighbourhood='Red Hook'] {

    text-name: [neighbourhood];
    text-allow-overlap: true;
    text-halo-fill: white;
    text-halo-radius: 1;
    text-size: 10;

    text-face-name: 'Open Sans Bold';
    text-fill: #444444;
    text-transform: uppercase;
    text-wrap-width: 50;
    text-character-spacing: 1;
    
    [zoom>=14]{text-size: 12;}
  }
}
```
### Task 8: Publish the map!
