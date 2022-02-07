### Data structure    
{id: "user_id", art_url: "art_url"}

Are we storing an array of objects on the server? Like this:   
{id: "user_id", art_url: "art_url"}, {id: "user_id", art_url: "art_url"}    
[ {}, {} ]

{ [ {}, {} ] }

If we want to store an array in the value of the object:

collection: "liked"
create_time: "2022-01-26T12:02:11Z"
key: "liked_5264dc23-a339-40db-bb84-e0849ded4e68"
permission_read: 2
permission_write: 1
update_time: "2022-02-03T14:11:23Z"
user_id: "5264dc23-a339-40db-bb84-e0849ded4e68"
value:
    arrObj: Array(2)
[
          0:
          {
          art_key: "drawing/5264dc23-a339-40db-bb84-e0849ded4e68/4_blauwSpotlijster.png",
          user_id: "5264dc23-a339-40db-bb84-e0849ded4e68"
           }

          1:
          {
          art_key: "drawing/5264dc23-a339-40db-bb84-e0849ded4e68/geelCoral.png",
          user_id: "5264dc23-a339-40db-bb84-e0849ded4e68"
           }
]


### The functionality can be found in the class ArtworkList.js

1. check if it exists on the server
1.b If the Liked object does not exists, create the object
1.c if the object exists, parse it to local array (ManageSession.allLiked)

We get a server Object with

    [listObjects("Liked", ManageSession.userProfile.id, 10)]

This is a promise, so we use Promise.all() to resolve a async/ await function inline.
Promise.all is easier to use then Promise, because it gives the result in one line

    Promise.all([listObjects("Liked", ManageSession.userProfile.id, 10)])
      .then((rec) => {
        ManageSession.allLiked = rec[0]
      })

If the Liked Object does not exists the Promise returns an empty array. The first member of the Promise Array is empty:

    [Array(0)] 0: []

If the Liked Object has content, then the Object in inside a one element array. Like so:

    collection: "Liked"
    create_time: "2022-01-12T12:31:53Z"
    key: "all"
    permission_read: 2
    permission_write: 1
    update_time: "2022-01-13T15:45:02Z"
    user_id: "5264dc23-a339-40db-bb84-e0849ded4e68"
    value: {5264dc23-a339-40db-bb84-e0849ded4e68:, 'blueDolfin1'}
    version: "d1be852d6a66654ec9faa878fcb41b7d"

Parse the data further with `rec[0][0].value`

    {5264dc23-a339-40db-bb84-e0849ded4e68:, 'blueDolfin1'}


Data of Artwork List, with `listImages("drawing", this.location, 100)`

    collection: "drawing"
    create_time: "2022-01-18T18:36:17Z"
    key: "blauwSpotlijster"
    permission_read: 1
    permission_write: 1
    update_time: "2022-01-18T18:44:30Z"
    user_id: "5264dc23-a339-40db-bb84-e0849ded4e68"
    value:
    json: "drawing/5264dc23-a339-40db-bb84-e0849ded4e68/4_blauwSpotlijster.json"
    url: "drawing/5264dc23-a339-40db-bb84-e0849ded4e68/4_blauwSpotlijster.png"
    version: 4

***
### Final Code

    Promise.all([listObjects("Liked", ManageSession.userProfile.id, 10)])
      .then((rec) => {
        console.log(rec[0][0].value)
        if (rec[0].length > 0){
        ManageSession.allLiked = rec[0][0].value  
        } else {
          ManageSession.allLiked = {}
          console.log(ManageSession.allLiked)
        }
      }) 