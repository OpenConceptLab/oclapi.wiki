## Users
```
GET /user            # Get currently authenticated user
GET /users/:user     # Get public information about a user
GET /users           # List all users
POST /user           # Update currently authenticated user
POST /users          # Create new user
POST /users/:user    # Update user
DELETE /users/:user  # Deactivate user account

# Get organizations that user is a member of
GET /user/orgs
GET /users/:user/orgs 
```

## Organizations
```
GET /orgs/:org          # Get organization
GET /orgs               # List all organizations
GET /users/:user/orgs   # List all organizations of which user is a member
GET /user/orgs          # List organizations of which authenticated user is a member
POST /orgs              # Create new organization
POST /orgs/:org         # Update organization

GET /orgs/:org/members  # List members of an organizations
GET /orgs/:org/members/:user # Get organization member status
DELETE /orgs/:org/members/:user # Remove member from organization

DELETE /orgs/:org       # Deactivate organization
```

## Sources
```
# Get a source
GET /orgs/:org/sources/:source
GET /users/:user/sources/:source
GET /user/sources/:source

# List sources owned by a specific user or organization
GET /orgs/:org/sources
GET /users/:user/sources
GET /user/sources

# List all public sources
GET /sources

# Create source
POST /orgs/:org/sources
POST /users/:user/sources    # superuser only
POST /user/sources

# Edit source
POST /orgs/:org/sources/:source
POST /users/:user/sources/:source    # superuser only
POST /user/sources/:source

# Deactivate source
DELETE /orgs/:org/sources/:source
DELETE /users/:user/sources/:source    # superuser only
DELETE /user/sources/:source
```

## Source Versions
```
# Get latest released version information of a source
GET /user/sources/:source/latest
GET /users/:user/sources/:source/latest
GET /orgs/:org/sources/:source/latest

# Get specific version information of a source
GET /user/sources/:source/:version
GET /users/:user/sources/:source/:version
GET /orgs/:org/sources/:source/:version

# Get version information of the children of a specific source version
GET /user/sources/:source/:version/children
GET /users/:user/sources/:source/:version/children
GET /orgs/:org/sources/:source/:version/children

# List source versions
GET /user/sources/:source/versions
GET /users/:user/sources/:source/versions
GET /orgs/:org/sources/:source/versions

# Create new version of a source
POST /user/sources/:source/versions
POST /users/:user/sources/:source/versions
POST /orgs/:org/sources/:source/versions

# Edit a version of a source
POST /user/sources/:source/:version
POST /users/:user/sources/:source/:version
POST /orgs/:org/sources/:source/:version

# Deactivate a version of a source
DELETE /user/sources/:source/:version
DELETE /users/:user/sources/:source/:version
DELETE /orgs/:org/sources/:source/:version
```

## Collections
```
```

## Concepts
```
```

## Stars
```
```