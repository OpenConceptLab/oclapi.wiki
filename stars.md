* [Overview](collections#overview)

## Overview
The API exposes a representation of `stars` that denote user preference for a resource, which can be used to aid in organization and prioritizing of content especially for display. Users may "star" or "unstar" concepts, similar to stars in Gmail. Stars may be used to improve search results through smart sorting if a user is logged in.

### Example uses
```
GET /rest/v1/stars?username=jdoe       # get all stars for the user
GET /rest/v1/stars?concept=1234        # get all stars for the concept
GET /rest/v1/stars?collection=1234
GET /rest/v1/stars?resource=1234
GET /rest/v1/stars?username=jdoe&concept=1234   # get star for specific user and concept

or

# source
POST /stars?username=jdoe&type=Source&owner=WHO&ownerType=Organization&source=ICD-10
POST /stars?username=jdoe&type=Source&org=WHO&source=ICD-10
POST /stars?username=jdoe&type=Source&user=jpayne&source=MySource

# collection
POST /stars?username=jdoe&type=Collection&owner=MCL&ownerType=Organization&collection=Community-MCH
POST /stars?username=jdoe&type=Collection&org=MCL&collection=Community-MCH
POST /stars?username=jdoe&type=Collection&user=jpayne&collection=MyCollection

# concept
POST /stars?username=jdoe&type=Concept&owner=WHO&ownerType=Organization&source=ICD-10&concept=A15.1
POST /stars?username=jdoe&type=Concept&org=WHO&source=ICD-10&concept=A15.1
POST /stars?username=jdoe&type=Concept&user=jpayne&source=MySource&concept=5913

# org
POST /stars?username=jdoe&type=Organization
```

To set the status of a star to "on" for a particular user: <br>
`POST /rest/v1/star?username=jdoe&concept=12345`  <br>

To remove a star for a user: <br>
`DELETE /rest/v1/star?username=jdoe&concept=12345`

## Get the star status of a resource for a user
```
GET /rest/v1/star?username=jdoe&resource=...
```

## List the stars for a user
```
GET /rest/v1/star?username=jdoe
```

## List the stars for a resource
```
GET /rest/v1/star?resource=...
```

## Add a star to a resource for a user
```
POST /rest/v1/star?username=jdoe&resource=...
```

## Remove a star from a resource for a user
```
DELETE /rest/v1/star?username=jdoe&resource=...
```

