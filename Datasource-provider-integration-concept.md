# Concept

This concepts describes the idea on how we could integrate various data-providers

##  Integrator-App:
* Fetches Data from a specific Datasource
* Transforms the data into the stayhome-format (JSON)
* POST's single/bulk requests to the Sync-Service (JSON)
* Correlation-Id=externalId+sourceSystem
* Their Job runs periodically 

## Sync-Service

GitHub: https://github.com/pavax/stayhome-sync-service

* Receives Data from the Integrator-Apps
* Resolves the zip code to the stayhome internal NPA-id
* Checks if there is already an Request/Business having the correlation-Id (externalId+sourceSystem)
* Resolves the ZipCode to the NPA-ID
* Generate a checksum over some fields (description, name, zip, categories etc.)
* If there is a existing Request use it's uuid for the POST (update) else POST a new one (create)


### Sync-Service JSON Input (Example)
```json
{
  "categories": string // opt
  "delivery": "string", // opt
  "description": "string", // req
  "contact": "string",  // opt
  "email": "string",  // opt
  "id": "1234", // req
  "name": "string", //req
  "phone": "", // opt
  "providerName": "datasource-xy", // req
  "website": "string", //opt
  "location": "string" // opt
}
```



