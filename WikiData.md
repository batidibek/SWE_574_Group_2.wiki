### Description
WikiData is used to store structured data that is used on Wikimedia sites and applications. It is language independent as every entity (an item) has a unique identifier assigned to it. Usually these articles are subjects of WikiPedia articles but the system is not limited by such a constraint and is very flexible. Items can also have a properties and values assigned to it. 

### Query use cases

To provide a simple use case, let us consider France, whcich has a unique identifier - Q142. Whenever Q142 is quoted, it will stand for France, hence the object will be the same in all languages. The capital of France is Paris and that is indicated by a property P36 (capital) of item Q3624078 (sovereign state). This property identifier will also be true for any other country and will display the corresponding capital city. In the example below, we will choose "sovereign state" as our item and get the capitals (can be accessed at https://w.wiki/HMg):

```SQL
SELECT ?country ?countryLabel ?capital ?capitalLabel
WHERE
{
  ?country wdt:P31 wd:Q3624078;
           wdt:P36 ?capital.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }
}
order by asc(str(?countryLabel))
```
This query returns a table with four columns and sorted alphabetically. The WikiData query tool can be used further to display graphs and charts and various other visual data representation methods.

In the next case, we will fetch recorded earthquakes that happened in turkey (https://w.wiki/HMo):

```SQL
SELECT ?quakeLabel ?coordinates ?date ?magnitude
Where 
{
  ?quake wdt:P31 wd:Q7944 .
  ?quake wdt:P17 wd:Q43 .
  ?quake wdt:P625 ?coordinates . 
  ?quake wdt:P585 ?date .
  OPTIONAL {
      ?quake wdt:P2527 ?magnitude .
  
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en" . }
}
```
We have now obtained the earthquake labels, coordinates, date and an optional magnitude if applicable. Using the WikiData tools we can pinpoint these events on the map or create a timeline.