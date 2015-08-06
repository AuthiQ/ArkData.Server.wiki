# Endpoints

## Search
Can be used to search for users or tribes by Character name, Steam name or tribe name.

Endpoint: `/Search?type=[Player|Tribe]&q=[String]`

**Parameter type:**
The search type can be set to player or tribe.

**Parameter q:**
The string to search for.


### Request example
**Request**
```
GET /Search?type=tribe&q=a
Authorization: Bearer b156070548054806a3c8095eb83a8ddbb9f0b725bc9b42548b76b4fd448c7f8a
```
**Response Headers**
```
Content-Length: 73 
Content-Type: application/json 
Server: Microsoft-HTTPAPI/2.0
```
**Response Data**
```
[
    {
        "Id": 1866265798,
        "Name": "Clan MacKenzie",
        "Owner": 305600117,
        "Members": 4
    }
]
```
