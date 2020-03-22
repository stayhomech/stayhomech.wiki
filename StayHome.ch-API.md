# Requests endpoint

The API provides a /requests endpoint that must be used to add/update/remove requests. Each request is identified by a unique UUID. The following exposed fields are defines :

Field | Access | Searchable | Type | Description
:--- | :---: | :---: | :---: | :---
**ttl** | RW | No | Integer | Number of seconds to keep the Request in the database. This is used to automatically remove Requests and matching Business(es) if the datasource-provider is not updating the Request frequently. The TTL value can be chosen by the datasource-provider and must be updated on each Request update.
**name** | RW | No | Varchar(255) | Name of the business
**description** | RW | No | Text | Description of the business
**location** | RW | No | Text | Location information of the business
**category** | RW | No | Text | The content of this field is used to choose matching categories when creating the Business
**delivery** | RW | No | Text | The content of this field is used to determine the delivery perimeter of the service
**checksum** | RW | No | Varchar(255) | The content of this field must be a checksum representing the content of the Request. If this checksum change, all matching Businesses will be flagged for manual review. Don't change this field at every update !
source_uuid | RW | Yes | Varchar(255) | This field can be used to store an arbitrary string that can serve as a statefull reference the stateless providers
contact | RW | No | Varchar(255) | Raw contact information
website | RW | No | Varchar(255) | Website URL
phone | RW | No | Varchar(255) | Phone number
email | RW | No | Varchar(255) | Email address
uuid | RO | Yes | UUID | Unique ID of the request generated at creation. This ID must be used to reference a Request in any further interaction
handled | RO | No | Boolean | Defines if the Request has been handled already
deleted | RO | No | Boolean | Defines if the Request has been deleted
creation | RO | No | DateTime | Creation time of the request
update | RO | No | DateTime | Time of last update

Fields in bold are mandatory.