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
https://firebase.google.com/docs/auth/web/start?authuser=0#sign_up_new_users

### Login
```js
 fbAuth.login(email, password).then((user) => {
        console.log(user);
    }).catch((error) => {
        console.log(error);
    });
```
https://firebase.google.com/docs/auth/web/start?authuser=0#sign_in_existing_users

### Send verification email
```js
fbAuth.sendEmailVerification().then(() => {
        console.log("send email verification");
    }).catch((error) => {
        console.log(error);
    });
```
https://firebase.google.com/docs/auth/web/manage-users?authuser=0#send_a_user_a_verification_email

### Send password reset email
```js
fbAuth.sendEmailVerification().then((res) => {
        if (res) console.log("send email verification");
    }).catch((error) => {
        console.log(error);
    });
```
https://firebase.google.com/docs/auth/web/manage-users?authuser=0#send_a_password_reset_email

### Log out
```js
fbAuth.logout().then((res) => {
        if(res) console.log("logout");
    }).catch((error) => {
        console.log(error);
    });
```
https://firebase.google.com/docs/auth/web/password-auth?authuser=0#next_steps

### Get user info
```js
fbAuth.getUserInfo().then((userInfo) => {
        console.log(userInfo);
    }).catch((error) => {
        console.log(error);
    });
```
https://firebase.google.com/docs/auth/web/manage-users?authuser=0#get_a_users_profile

### Update user info
```js
let data = {
        displayName: "innis",
        //phoneNumber: "0912345678",
        photoURL: "url",
    }
// update profile can't update phoneNumber, need to use phone auth

fbAuth.updateUserInfo(data).then((user) => {
        console.log(user);
    }).catch((error) => {
        console.log(error);
    });
```
https://firebase.google.com/docs/auth/web/manage-users?authuser=0#update_a_users_profile

### Update password
```js
fbAuth.updatePassword(password).then((res) => {
        console.log(res);
    }
    ).catch((error) => {
        console.log(error);
    });
```
https://firebase.google.com/docs/auth/web/manage-users?authuser=0#set_a_users_password

### Delete Account
```js
fbAuth.deleteAccount().then(() => {
        console.log("delete account");
    }).catch((error) => {
        console.log(error);
    });
```
https://firebase.google.com/docs/auth/web/manage-users?authuser=0#delete_a_user

### Reauthenticate
```js
fbAuth.reauthenticate(password).then(() => {
        console.log("reauthenticate");
    }).catch((error) => {
        console.log(error);
    });
```
https://firebase.google.com/docs/auth/web/manage-users?authuser=0#re-authenticate_a_user