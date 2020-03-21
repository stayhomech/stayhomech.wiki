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

### Sync-Service JSON Input (DRAFT)
```json
{
    "id": "string",
    "name": "string",
    "description": "string",
    "zip": "string (eg: 1234)",
    "website": "string",
    "phone": "string",
    "email": "string",
    "category": "string",
    "delivery": "string"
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

Possible Deletion Strategy:

As it is not so easy to build the difference-set of the source-system (master) and our system I propose to use a TTL based approach to delete entries. Every other approach implies a stateful servie to build the difference-set.

TTL-Approach:

- Every Request/Business on the Backend has a TTL (Time-To-Live) Flag
- The TTL is re-newed every time we update an existing entry 




