### Comment

**URI:** `/rest/v1/comment/judy?concept=123`

Users may add comments or annotation to a concept (or collection) similar to a discussion board. Example:

```
POST /rest/v1/comment/judy?concept=123`
Body content:
{
  "username": "judy",
  "comment": "body of the comment goes here..."
}
```

#### Core properties
```
uuid
username
comment
dateCreated
```

#### Comment URIs

URL | Description | Response Code
--- | --- | ---
`GET rest/v1/comment/jdoe?concept=123` | Returns the comment status of the concept 123 by user Judy | OK <br> Success <br> Not Found
`GET rest/v1/comment/jdoe?collection=123` | Returns the comment status of the collection 123 by user Judy | OK <br> Success <br> Not Found
`GET rest/v1/comment/?concept=123` | Returns a list of users who made comments on the concept and the date when it was starred (Full representation) | OK <br> Success <br> Not Found
`GET rest/v1/comment/?collection=123` | Returns a list of users who left comments on the collection and the date when it was starred (Full representation) | OK <br> Success <br> Not Found
`GET rest/v1/comment/jdoe?concept=123` | Returns the comment status of the concept 123 by user Judy | OK <br> Success <br> Not Found
`GET /rest/v1/comment?username={username}` | gets all concepts and collections that the user has left comments on | OK <br> Success <br> Not Found         
`POST rest/v1/comment/jdoe?concept=123` | adds a comment to the concept 123 by user jdoe | OK <br> Success <br> Not Found
`POST rest/v1/comment/jdoe?collection=123` | adds a comment to the collection 123 by user jdoe | OK <br> Success <br> Not Found
`DELETE rest/v1/comment/jdoe?concept=123` | deletes a comment to the concept 123 by user jdoe | OK <br> Success <br> Not Found
`DELETE rest/v1/comment/jdoe?concept=123` | deletes a comment to the collection 123 by user jdoe | OK <br> Success <br> Not Found

### Notes (Already incorporated)

```
GET /rest/v1/comment?username={username}         # get all comments that the user created
GET /rest/v1/comment?type={concept/collection}   # filter comments by the type of object
GET /rest/v1/comment?conceptid={conceptid}       # filter comments by conceptid
GET /rest/v1/comment?source={source}             # filter comments by source

POST /rest/v1/comment
{
  "conceptid": {conceptid},
  "username": {username},
  "comment": "...comment body..."
}

DELETE /rest/v1/comment/uuid
```
