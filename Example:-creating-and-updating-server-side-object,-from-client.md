Example: Liked array of artworks
1. check if it exists on the server
1.b If the Liked object does not exists, create the object
1.c if the object exists, parse it to local array (ManageSession.allLiked)

We get a server Object with

    [listObjects("Liked", ManageSession.userProfile.id, 10)]

This is a promise, so we use Promise.all() to resolve a async/ await function inline.
Promise.all is easier to use then Promise, because it gives the result in one line

    Promise.all([listObjects("Liked", ManageSession.userProfile.id, 10)])
      .then((values) => {
        ManageSession.allLiked = values[0]
      })

If the Liked Object does not exists the Promise returns an empty array. The first member of the Promise Array is empty:

    [Array(0)] 0: []