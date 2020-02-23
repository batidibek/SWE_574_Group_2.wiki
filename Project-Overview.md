# Project Description: Experiencing the City

**General Description:**

Urban life is a shared experience. Those who live in the city experience various aspects of living in the city. Sharing this information (may it be a complaint, facts, or something pleasant) can be very beneficial. This includes information about health, transportation, disaster management, safety, public services, and much more. Furthermore, all persons deserve access to this information regardless of their abilities. 

In this project, we will develop an application where users can share semantically structured information about city life. They will be able to post information about their experiences. They will be able to create community-specific data types for reporting such information, such as post types for reporting accessibility violations.


This application must support:
* Specification of community specific data types, such as reporting a violation (type, location, description, media)
* Create posts relevant to urban life (accessible locations, places to work, good bazaars, traffic)
* Update the status of a reported complaint (fixed, in progress, still same, ...)
* Semantic search for posts
* Summary Reports of posts
* Posts must support typical web types (json-ld)
* Make comments on posts
* Flag inappropriate posts
* Semantic tagging
* Allow users to create audio versions of posts
* Add related information for tips, hints, people and organizations to posts
* Subscribe to posts, types of posts and get notifications


The subscription and notification should be handled using [W3C Activity Streams 2.0 ](https://www.w3.org/TR/activitystreams-core/)

For Istanbul a good resources may be found at: [IBB Veri setleri](https://data.ibb.gov.tr/dataset)