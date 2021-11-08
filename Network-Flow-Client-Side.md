Graphical flow of the network:
[Figma: network flow client](https://www.figma.com/file/v1VYHMOh1OW8Gy0bhY1g7K/artworld-network-architecture?node-id=0%3A1)
## 1. App.Svelte Is the Session empty? 
session (https) -> token, expiration

## 2. yes, the Session is empty:
login.Svelte
session.js

```
let storedSession = localStorage.getItem("Session")

export const Session = writable(storedSession ? JSON.parse(storedSession) : null);

Session.subscribe((value) => {
    if (value) {
        manageSession.sessionStored = value; //! push the Session with url to manageSession
        localStorage.setItem('Session', JSON.stringify(value))
     }
    else localStorage.removeItem('Session'); // for logout
  })


let profileStore = localStorage.getItem("profile")
export const Profile = writable(profileStore ? JSON.parse(profileStore) : null);
Profile.subscribe((value) => {
        localStorage.setItem('profile', JSON.stringify(value));
        manageSession.userProfile = value //! push the profile with url to manageSession
        // console.log("Profile.subscribe((value)")
        // console.log(value)
    }
    else localStorage.removeItem('profile'); // for logout
```

```
client.authenticateEmail(email, password, create)
    .then((response)=> {  Session.set(session)
getAccount() }
```
## 3. No the Session is not empty -> MainMenu.js

```
   //* check if the user profile is loaded, to be able to send the player to the right location
    if (typeof (manageSession.userProfile.meta.location) != "undefined") {
      this.launchLocation = manageSession.userProfile.meta.location + "_Scene"
      console.log(this.launchLocation)
      
      this.checkSceneExistence()
    } else {
      getAccount("", true)
        .then(rec => {
          manageSession.freshSession = rec
          //! only set the menu button visible if the user data is downloaded!
          this.launchLocation = manageSession.freshSession.meta.location
+ "_Scene"
          this.checkSceneExistence()
        })
    }
  } //create

  checkSceneExistence() {
    //check if this.launchLocation exists in SCENES
    const locationExists = SCENES.includes(this.launchLocation)
    //if location does not exists; launch default location
    if (!locationExists) {
      //set to fail-back scene
      manageSession.location = "location1"
      manageSession.launchLocation = manageSession.location + "_Scene"
    } else {
      manageSession.location = manageSession.userProfile.meta.location
    }
    this.playBtn.setVisible(true)
  }
```

## 4A. networkBoot_Scene.js
```
manageSession.createPlayer = true
    
 await manageSession.createSocket()
      .then(rec => {
        console.log(manageSession.launchLocation)
        this.scene.launch(manageSession.launchLocation)
})
```

## 4B. manageSession.js

```
createSocket

socket.connect

getStreamUsers (“join”, this.location)

socket.onstreampresence
```

## 5. locationX_Scene.js

```
manageSession.createPlayer = true
 
loadAndCreatePlayerAvatar()
attachtAvatarToPlayer()

createOnlinePlayers()
attachtAvatarToOnlinePlayer(player, preExisting)
```

## 6. CHANGE LOCATIONS
LocationA:
```
manageSession.socket.rpc("leave", locationA)


 setTimeout(() => {
      manageSession.location = location
      manageSession.createPlayer = true
      manageSession.getStreamUsers("join", locationB)
      this.scene.start(locationScene)
    }, 1000)
```
LocationB:
```
manageSession.createPlayer = true
 
loadAndCreatePlayerAvatar()
attachtAvatarToPlayer()

createOnlinePlayers()
attachtAvatarToOnlinePlayer(player, preExisting)
```
