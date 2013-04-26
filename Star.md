### Overview

The API exposes a representation of a `star` resource that denoted users preference for a concept, source or collection. This allows for customization of user preference for continued terminology use eg when the user is logged in and searches for a concept, the index should be searched in order of user preference(i.e search starred sources first). Users may "star" or "unstar" concepts, similar to adding  stars to an email in Gmail. The status of a star is queried or set for a user through GET, POST or DELETE by specifying the object that you wish to request the star for (can be a concept, collection or repository resource)

Example uses:
```
GET /rest/v1/star?username=jdoe
GET /rest/v1/star?concept=1234  #default returns the starCount and the urls of the users that starred them
GET /rest/v1/star?collection=1234
GET /rest/v1/star?resource=1234
```

To set the status of a star to "on" for a particular user: <br>
`POST /rest/v1/star?username=jdoe&concept=12345`  <br>

To remove a star for a user: <br>
`DELETE /rest/v1/star?username=jdoe&concept=12345`

**URI:** `/rest/v1/star`

### Core properties

```
uuid
url
username
dateStarred
resource # can be concept/collection or source .. that was starred by user. Return ref {type/url}
properties        
links
resourceVersion
```

### Representations

GET Ref | GET Default | GET Full | POST Create | PUT Update
--- | --- | --- | --- | ---
uuid <br> url | uuid <br> url <br> username  <br> dateStarred <br> resource <br> state <br> properties <br> links  <br> resourceVersion  | uuid <br> url <br> username  <br> dateStarred <br> resource <br> state <br> properties <br> links  <br> resourceVersion  | resource (eg concept UUID) <br> state <br> username | resource (eg concept UUID <br> state <br> username 

### URIs

URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/star?username=jdoe&concept=123` | Returns the user's star status for concept 123 (answer is on true or false) | OK / Success <br> Not Found
`GET /rest/v1/star?username=jdoe&collection=123` | Returns the user's star status for collection 123 | OK / Success <br> Not Found
`GET /rest/v1/star?concept=123` | Returns a list of stars for the concept in full representation | OK / Success <br> Not Found
`GET /rest/v1/star?collection=123` | Returns a list of stars for the collection in full representation | OK / Success <br> Not Found
`GET /rest/v1/star/starCount?concept=123` | Get a total count of the stars selected for concept 123<br>Is it advisable to return this number in the header of a `GET /rest/v1/star?concept=123` ??? | OK / Success <br> Not Found
`GET /rest/v1/star/starCount?collection=123` | Get a total count of the stars selected for collection identified 123<br>Is it advisable to return this number in the header of a `GET /rest/v1/star?collection=123` ??? | OK / Success <br> Not Found
`GET /rest/v1/star?username={username}` | get all concepts & collections that the user has starred | OK / Success <br> Not Found
`POST /rest/v1/star?username=jdoe&concept=12345` | Sets the star state to "on" for the concept/user. Message body is ignored. | OK / Success <br> Not Found  <br> Duplicate/No change??
`POST /rest/v1/star?username=jdoe&collection=1234` |Sets the star state to "on" for the collection/user. Message body is ignored.| OK / Success <br> Not Found <br> Duplicate/No change??
`DELETE /rest/v1/star?username=jdoe&concept=12345` |Sets the star state to "off" for the concept/user.| OK / Success <br> Not Found 
`DELETE /rest/v1/star/jdoe?collection=12345` |Sets the star state to "off" for the collection/user.| OK / Success <br> Not Found 

### Output Samples

A sample GET request 

```
{
 "starCount": "4", #Star count
     {
         "uuid" : "bwhefw82-ur2usdmf-ndefwee",
         "url" : "http://www.openconceptlab.org/api/rest/v1/star/bwhefw82-ur2usdmf-ndefwee",
         "username": "judy",
         "dateStarred": "2011-04-14T16:00:49Z",
         "resource": [
               { 
                  "type" : "collection",
                  "display" : "Rapid SMS default",
                  "url" : "http://www.openconceptlab.org/api/rest/v1/collection/8d492ee0-c2cc-11de-8d13-0010c6dffd0f",
               }
         ],
         "properties":  [],
         "links": [
                     {
                               "uri": "http://www.openconceptlab.org/api/rest/v1/star/bwhefw82-ur2usdmf-ndefwee",
                               "rel": "self"
                     }
           ],                
          "resourceVersion": "0.9"
     }
}

```

Sample ` POST /rest/v1/star/jdoe?concept=12345 ` <br>

```
{
  "conceptid": {conceptid},
  "username": {username}
}
```

Sample `DELETE /rest/v1/star/jdoe?concept=12345` 

```
{
  "conceptid": {conceptid},
  "username": {username}
}
```