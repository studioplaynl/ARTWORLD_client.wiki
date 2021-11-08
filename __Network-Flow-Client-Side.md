1. App.Svelte
Is the Session empty?

2. yes, the Session is empty:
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
