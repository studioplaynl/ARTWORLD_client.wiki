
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

Parse the data further with _rec[0][0].value_

    {5264dc23-a339-40db-bb84-e0849ded4e68:, 'blueDolfin1'}


Data of Artwork List:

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
      }) Example: Liked array of artworks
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

Parse the data further with _rec[0][0].value_

    {5264dc23-a339-40db-bb84-e0849ded4e68:, 'blueDolfin1'}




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