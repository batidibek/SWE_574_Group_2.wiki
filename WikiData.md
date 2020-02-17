```SQL
SELECT ?quakeLabel ?coordinates ?date ?magnitude
Where {
  ?quake wdt:P31 wd:Q7944 .
  ?quake wdt:P17 wd:Q43 .
  ?quake wdt:P625 ?coordinates . 
  ?quake wdt:P585 ?date .
  OPTIONAL {
      ?quake wdt:P2527 ?magnitude .
    }
  
  SERVICE wikibase:label {    
    bd:serviceParam wikibase:language "en" .
  }

}
```
