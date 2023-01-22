# Firebase-Api-Encapsulation


# Firebase Store
### Usage
```js
const fbStore = new FBStore();
fbStore.isMerge = true;
fbStore.debug = false;
fbStore.useCache = true;
```
`isMerge`:
Used to control the behavior when overwriting the same file.
`isMerge` default value is `true`: merge
```js
// original
const user = {
    name: "innis",
    password: "123456"
};
```
```js
// call write method
const user = {
    password: "654321",
    gender: "male"
};
fbStore.write("users", user,"1");
```
```js
// result
const user = {
    name: "innis",
    password: "654321",
    gender: "male"
};
```

`isMerge` is `false`: override
```js
// original
const user = {
    name: "innis",
    password: "123456"
};
```
```js
// call write method
const user = {
    password: "654321",
    gender: "male"
};
fbStore.write("users", user,"1");
```
```js
// result
const user = {
    password: "654321",
    gender: "male"
};
```

https://firebase.google.com/docs/firestore/manage-data/add-data?authuser=0#set_a_document

`debug `:
Output the request details for each firebase in the console
Default value is `false`, close log detail
Set `true`, all request details and request results will be loged

`useCache`
Default value is `true`. Because firebase has a limit on the number of reads and writes, it is very important to use caching mechanism for reading collection, which consumes a lot of reading and writing. So FBStore will keep cache after call readCollection() method everytime
```
const fbStore = new FBStore();
let data = fbStore.readCollection("users")

let cache = fbStore.cache.users
```

#### Write
Use the automatically generated id
```js
const user = {
    name: "innis",
    password: "654321",
    gender: "male"
};

const fbStore = new FBStore();
let docID= await fbStore.write("users", user);
console.log(docID)

// FHVCiojIyhBfFNZaYadj
```
Use the custom id
```js
const user = {
    name: "innis",
    password: "654321",
    gender: "male"
};

const fbStore = new FBStore();
let res = await fbStore.write("users", user, 11);
console.log(res)

// true
```

https://firebase.google.com/docs/firestore/manage-data/add-data?authuser=0#add_a_document

#### Update
```js
const user = {
    name: "innis",
    password: "654321",
    gender: "male"
};

const fbStore = new FBStore();
let res = await fbStore.update("users", user, 11);
console.log(res)
// true
```
Update similar to write under `isMerge = false`, only updates specific fields and does not overwrite the entire document

https://firebase.google.com/docs/firestore/manage-data/add-data?authuser=0#update-data

#### Delete
```js
const fbStore = new FBStore();
let res = awaitfbStore.delete("users", 1111);
console.log(res)

// true
```

#### ReadDocument
```js
const fbStore = new FBStore();
const data = fbStore.readDocument("users", 1111)
```


#### ReadCollection
```js
const fbStore = new FBStore();
const data = fbStore.readCollection("users")
```


#### Query
Firebase supports querying data:
1. Compare
```js
["age", ">=", 20]
```

2. Contain
```js
["list", "array-contains", 1]
["list", "array-contains-any", [1, 2]]
```

3. Order
```js
["population", "desc"]
["age","asc"]
```

Usage
```js
let query = ["age", ">=", 20]
let data = await fbStore.query("users", query)

// output is array
```
```js
let queries = [["age", ">=", 20], ["age", "<=", 30]];
let data = await fbStore.query("users", queries)

// output is array
```
```js
let queries = [["age", ">=", 20], ["age", "<=", 30]];
let order = ["age", "asc"];
let data = await fbStore.query("users", queries, order)

// output is array
```

#### Use cache
```js
fbStore.readCollection("users").then(() => {
        fbStore.getCache("users").then((data) => {
            console.log(data);
        });
    });
```

# Firebase Storage
## Usage
### uploadFile
```js
let storage = new FBStorage();
    storage.debug = true;

    for (let file of files) {
        storage.uploadFile(file, file.name).then((url) => {
            console.log(url);
        }).catch((error) => {
            console.log(error);
        });
    }
```

### deleteFile
```js
let storage = new FBStorage();
    storage.debug = true;
    storage.deleteFile("123456.jpg").then((res) => {
        if (res) console.log("delete file success");
    }).catch((error) => {
        console.log(error);
    });
```

### getAllFiles
```js
let storage = new FBStorage();
    storage.debug = true;
    storage.getAllFiles().then((images) => {
        console.log(images);
    }).catch((error) => {
        console.log(error);
    });

// output
{
 filename: fileUrl
}
```
![image](https://user-images.githubusercontent.com/33682384/210538288-d7647971-789f-4fa7-8af9-a355991aaaf4.png)

# Analysis
## Uaage
```js
new Analysis().logEvent("event name");
```

With custom info
```js
new Analysis().logEvent("event name", { custom: "value" });
```

# Authentication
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

### Get user info(Abandoned)
```js
fbAuth.getUserInfo().then((userInfo) => {
        console.log(userInfo);
    }).catch((error) => {
        console.log(error);
    });
```
https://firebase.google.com/docs/auth/web/manage-users?authuser=0#get_a_users_profile

### Get current user
```js
fbAuth.getCurrentUser().then((user) => {
        console.log(user);
    }).catch((error) => {
        console.log(error);
    });

```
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
