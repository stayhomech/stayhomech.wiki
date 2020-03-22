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

# StayHome API

The API provides a /requests endpoint that must be used to add/update/remove requests. Each request is identified by a unique UUID. The following exposed fields are defines :

Field | Access | Searchable | Type | Description
:--- | :---: | :---: | :---: | :---
uuid | RO | Yes | UUID | Unique ID of the request generated at creation. This ID must be used to reference a Request in any further interaction
handled | RO | No | Boolean | Defines if the Request has been handled already
deleted | RO | No | Boolean | Defines if the Request has been deleted
creation | RO | No | DateTime | Creation time of the request
update | RO | No | DateTime | Time of last update
**ttl** | RW | No | Integer | Number of seconds to keep the Request in the database. This is used to automatically remove Requests and matching Business(es) if the datasource-provider is not updating the Request frequently. The TTL value can be chosen by the datasource-provider and must be updated on each Request update.
source_uuid | RW | Yes | Varchar(255) | This field can be used to store an arbitrary string that can serve as a statefull reference the stateless providers
**name** | RW | No | Varchar(255) | Name of the business
**description** | RW | No | Text | Description of the business
**location** | RW | No | Key | Integer key matching an NPA. This can be queried using the /npas endpoint.
website | RW | No | URL | Website URL
phone | RW | No | Phone number | Phone number
email | RW | No | Email | Email address
**category** | RW | No | Text | The content of this field is used to choose matching categories when creating the Business
**delivery** | RW | No | Text | The contant of this field is used to determine the delivery perimeter of the service
**checksum** | RW | No | Varchar(255) | The content of this field must be a checksum representing the content of the Request. If this checksum change, all matching Businesses will be flagged for manual review. Don't change this field at every update !

Fields in bold are mandatory.



