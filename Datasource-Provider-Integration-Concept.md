# Concept
This concepts describes the idea on how we could integrate various data-providers

##  Integrator-App:
* Fetches Data from a specific Datasource
* Transforms the data into the stayhome-format (JSON)
* POST's single/bulk requests to the Sync-Service (JSON)
* Correlation-Id=externalId+sourceSystem
* Their Job runs periodically 

## Sync-Service

* Receives Data from the Integrator-Apps
* Resolves the zip code to the stayhome internal NPA-id
* Checks if there is already an Request/Business having the correlation-Id (externalId+sourceSystem)
* Performs an update or create  

Possible Deletion Strategy:

As it is not so easy to build the difference-set of the source-system (master) and our system I propose to use a TTL based approach to delete entries. Every other approach implies a stateful servie to build the difference-set.

TTL-Approach:

- Every Request/Business on the Backend has a TTL (Time-To-Live) Flag
- The TTL is re-newed every time we update an existing entry 




