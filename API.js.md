## uploadImage(name, type, json, img, status)

## listImages(type, user, limit)

## getUploadURL(type, name, filetype)


## updateObject(type, name, value, pub)

Example (addressbook):

```
const value = '{"user_id": "b9ae6807-1ce1-4b71-a8a3-f5958be4d340", "posX": "500", "posY": "110"}'
const type = "addressbook"
const name = type + "_" + ManageSession.userProfile.id
const pub = 2

updateObject(type, name, value, pub)
```


## getAccount(id, avatar)
```
{
“id”: “b9ae6807-1ce1-4b71-a8a3-f5958be4d340”,


“username”: “user1”,


“avatar_url”: “avatar/b9ae6807-1ce1-4b71-a8a3-f5958be4d340/1.png”,


“lang_tag”: “en”,


“metadata”: “{\”azc\”: null, \”role\”: \”admin\”}”,
“online”: true,


“create_time”: “2021-08-12T15:08:40Z”,


“update_time”: “2021-08-31T13:20:58Z”,


“url”: “https://artworldstudioplay.s3.eu-central-1.amazonaws.com/avatar/b9ae6807-1ce1-4b71-a8a3-f5958be4d340/1.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAR7FDNFNP252ENA7M%2F20210903%2Feu-central-1%2Fs3%2Faws4_request&X-Amz-Date=20210903T102804Z&X-Amz-Expires=86400&X-Amz-SignedHeaders=host&X-Amz-Signature=f3b9b09d7fc80094c460c8434da77e41d1dfacdcaa5bd211099b711647f2f1d4”


}
```
The url is the actual avatar url, the url is called via getAccount, getUrl, but with a couple of await functions it takes a bit for the url to load via the getAccount function.

## getAvatar(avatar_url)

## uploadAvatar(data)

## deleteFile(type,file,user)


## adding data (eg locations) to the backend
`function updateObject(type, name, value, pub)`

Example:  
type: "home" (collection)  
name = "hansjes huisje" (key)  
value = object with keys (value)  
pub: permission_read (pub)  

updateObject("location", name, value, true)

## Query all types
`function listObjects(type, userID, limit)`

Example:

type = "location"

userID = per user, null to get all users

limit = how many you want to get(standard 100)

## listObjects(type, userID, limit)

### examples 
_getting a users home object_

    listObjects('home','5264dc23-a339-40db-bb84-e0849ded4e68')

returns the object:

```
[
  {
    "collection": "home",
    "key": "Amsterdam",
    "permission_read": 2,
    "permission_write": 1,
    "value": {
      "url": "home/5264dc23-a339-40db-bb84-e0849ded4e68/current.png",
      "posX": 228.16,
      "posY": 57.66,
      "userName": "user11"
    },
    "version": "d1be852d6a66654ec9faa878fcb41b7d",
    "user_id": "5264dc23-a339-40db-bb84-e0849ded4e68",
    "create_time": "2022-01-12T12:31:53Z",
    "update_time": "2022-01-13T15:45:02Z"
  }
]
```


## convert images

`convertImage(path,size, format)`

output:

`"https://d3hkghsa3z4n1z.cloudfront.net/fit-in/64x64/filters:trim()/avatar/4ced8bff-d79c-4842-b2bd-39e9d9aa597e/current.png?signature=cbda2578e5612c70c009ebc6e0424e9025078aa94517543b310bf01eedefb167"
`

size and format at not both required to work, either one or both will also function
for example:

`convertImage(path,, format)` 

This is a replacement for getAvatar()

if needed more filters can be added in the future, see:
https://docs.aws.amazon.com/solutions/latest/serverless-image-handler/thumbor-filters.html

`listAllObjects(type)`
type is bijvoorbeeld drawing, location, world enz...
is verplicht, als respons krijg je:

`
{
  "value": "{\"posX\": 123, \"posY\": 123}",
  "username": "user12",
  "user_id": "ac943677-b181-4113-98ec-6586fe2ab9cb",
  "key": "testhuisje",
  "collection": "home"
}
`
