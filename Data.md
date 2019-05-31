At first, I need an overview of German cities with mathematical faculties. I found it on the German website: www.studieren.de (studieren = to study). I’ll get the necessary information with the beautiful soup package.
The page looks like this:
 ![](https://github.com/an-co/Coursera_Capstone/blob/master/list_universities.png)

Then I’ll use the geopy.geocoders package from python to convert an address into latitude and longitude values. 
For example:
 ![](https://github.com/an-co/Coursera_Capstone/blob/master/Coordinates_Dresden.png)
With these information I’ll extract the top 100 venues of each city with the Foursquare API: 
  ![](https://github.com/an-co/Coursera_Capstone/blob/master/Foursquare_Dresden.png)
Afterwards I’ll check the categories and count the frequencies of them and cluster the cities with these features.


