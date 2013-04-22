### Star

**URI:** `/rest/v1/star`

Users may "star" or "unstar" concepts, similar to adding  stars to an email in Gmail. The status of a star is queried or set for a user through GET, POST or DELETE by specifying the object that you wish to request the star for (can be a concept, collection or repository resource)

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

#### Core properties

```
uuid
username
userUrl
dateStarred
lastUpdated
state {true/false}
starCount
```

### Representations

GET Ref | GET Default | GET Full | POST Create | PUT Update
--- | --- | --- | --- | ---
uuid <br> username | uuid <br> username <br> userUrl <br> dateStarred <br> lastUpdated <br> state <br> starCount | uuid <br> username <br> userUrl <br> dateStarred <br> lastUpdated <br> state <br> starCount  | resourceId (eg concept UUID) <br> state <br> username | resourceId (eg concept UUID <br> state <br> username 

#### Star URIs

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


#### Samples

A sample GET request 

```
{
 "starCount": "4", #Star count
     {
         "uuid" : "bwhefw82-ur2usdmf-ndefwee",
         "conceptuuid": "1wqeqwe-asdd-asdad", #can be collection uuid or source uuid
         "uri" : "/rest/v1/star/bwhefw82-ur2usdmf-ndefwee",
         "user": {
               "username": "judy",
               "uri" : "/rest/v1/user/useruuid"
         }
         "state": false,
         "dateStarred": "2011-04-14T16:00:49Z",
         "lastUpdated": "2011-04-14T16:00:49Z"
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
