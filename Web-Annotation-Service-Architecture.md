![](https://github.com/batidibek/SWE_574_Group_2/blob/development/images/annotation_architecture.png)   

* **API Layer:** Accepts HTTP requests with appropriate method (e.g. GET/POST/PUT/DELETE). Flask is used as a micro-service web framework.    

* **Service:** It consists of main service functions. Shares information with Database and Validator layers. Returns 'response' to API layer.

* **Database:** Creates engine for database connection. Adds, updates or deletes database table rows.

* **Validator:** Validates request body according to Web Annotation Data Model. Gets request body from service layer and returns if it is valid.