# JavaScript Version
## Prerequisites
1. Copy [authHandler.js](https://github.com/yuenci/Firebase-Api-Encapsulation/blob/master/JavaScript%20version/scripts/authHandler.js), [config.js](https://github.com/yuenci/Firebase-Api-Encapsulation/blob/master/JavaScript%20version/scripts/config.js) to your project

2. Go to [firbase console](https://console.firebase.google.com/) find your firebaseConfig and copy to [config.js](https://github.com/yuenci/Firebase-Api-Encapsulation/blob/master/JavaScript%20version/scripts/config.js)

3. import them to your script file:
```js
import { FBAuth } from "./scripts/authHandler.js";
```

4. Init Fairbase object:
```js
const fbAuth = new FBAuth();
```

5. Configure Fairbase object:
const fbAuth = new FBAuth();
fbStore.debug = false;

6. Call Fairbase object methods
```js
fbAuth.register(email, password).then((user) => {
        console.log(user);
    }).catch((error) => {
        console.log(error);
    });
```

## Usage
### Register
```js
fbAuth.register(email, password).then((user) => {
        console.log(user);
    }).catch((error) => {
        console.log(error);
    });
```

### Login
```js
 fbAuth.login(email, password).then((user) => {
        console.log(user);
    }).catch((error) => {
        console.log(error);
    });
```

### Send verification email
```js
fbAuth.sendEmailVerification().then(() => {
        console.log("send email verification");
    }).catch((error) => {
        console.log(error);
    });
```

### Send password reset email
```js
fbAuth.sendEmailVerification().then((res) => {
        if (res) console.log("send email verification");
    }).catch((error) => {
        console.log(error);
    });
```

### Log out
```js
fbAuth.logout().then((res) => {
        if(res) console.log("logout");
    }).catch((error) => {
        console.log(error);
    });
```

### Get user info
```js
fbAuth.getUserInfo().then((userInfo) => {
        console.log(userInfo);
    }).catch((error) => {
        console.log(error);
    });
```

### Update user info
```js
let data = {
        displayName: "innis",
        phoneNumber: "0912345678",
        photoURL: "url",
    }

fbAuth.updateUserInfo(data).then((user) => {
        console.log(user);
    }).catch((error) => {
        console.log(error);
    });
```

### Update password
```js
fbAuth.updatePassword(password).then((res) => {
        console.log(res);
    }
    ).catch((error) => {
        console.log(error);
    });
```

### Delete Account
```js
fbAuth.deleteAccount().then(() => {
        console.log("delete account");
    }).catch((error) => {
        console.log(error);
    });
```

### Reauthenticate
```js
fbAuth.reauthenticate(password).then(() => {
        console.log("reauthenticate");
    }).catch((error) => {
        console.log(error);
    });
```
