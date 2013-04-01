The API exposes a representation of comments on concepts, collections, and repository resources similar to a discussion board.

**URI:** `/rest/v1/comment`

Example:
```
POST /rest/v1/comment`
Body content:
{
  "username": "judy",
  "conceptid": "concept-uuid",
  "comment": "body of the comment goes here..."
}
```

#### Core properties
```
uuid
username
comment
dateCreated
lastUpdated
```

#### Comment URIs

URL | Description | Response Code
--- | --- | ---
`GET /rest/v1/comment` | Get/search all comments | OK <br> Success <br> Not Found
`GET /rest/v1/comment/[uuid]` | Get the specified comment | OK <br> Success <br> Not Found
`GET /rest/v1/comment?concept=123` | Get all comments for a specific concept | OK <br> Success <br> Not Found
`GET /rest/v1/comment?collection=123` | Get all comments for a specific collection | OK <br> Success <br> Not Found
`GET /rest/v1/comment?username=jdoe&concept=123` | Returns the comment status of the concept 123 by user Judy | OK <br> Success <br> Not Found
`GET /rest/v1/comment?username=jdoe&collection=123` | Returns the comment status of the collection 123 by user Judy | OK <br> Success <br> Not Found
`GET /rest/v1/comment?username={username}` | Gets all comments created by the specified user | OK <br> Success <br> Not Found         
`POST /rest/v1/comment` | Post a new comment based on the message contents | OK <br> Success
`PUT /rest/v1/comment/{uuid}` | Update a specific comment based on the message contents | OK <br> Success <br> Not Found
`DELETE /rest/v1/comment/{uuid}` | Delete a specific comment | OK <br> Success <br> Not Found

### Additional Filters

```
GET /rest/v1/comment?type={concept/collection}   # filter comments by the type of object
GET /rest/v1/comment?source={source}             # filter comments by source
```

### Examples
```
POST /rest/v1/comment
{
  "conceptid": {conceptid},
  "username": {username},
  "comment": "...comment body..."
}

DELETE /rest/v1/comment/uuid
```