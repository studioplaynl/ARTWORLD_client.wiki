Locations is being stored as an object in the database, with a collection name(the group where all these specific items get stored in), a key( to specify specifically that object) and the user Id. All 3 are mandatory to create, delete and find locations.

That means you can have multiple locations, within the same collection and with the same key, but from a different user.
This for instance makes it possible to search for all "userhouses" in "locationA".


## list Locations

`listObjects(type, userID, limit)`


## create/update locations
if you are admin(this gives you the possibility to create locations for other users):
`createObjectAdmin(id, type, name, value, pub)`

if not admin:
`updateObject(type, name, value, pub)`

## delete object
if admin:
`deleteObjectAdmin(id, type, name);`

if not admin:
`deleteObject(type, name)`
