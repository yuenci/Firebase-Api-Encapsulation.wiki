# JavaScript Version
## Prerequisites
1. Copy [authHandler.js](https://github.com/yuenci/Firebase-Api-Encapsulation/blob/master/JavaScript%20version/scripts/storageHandler.js), [config.js](https://github.com/yuenci/Firebase-Api-Encapsulation/blob/master/JavaScript%20version/scripts/config.js) to your project

2. Go to [firbase console](https://console.firebase.google.com/) find your firebaseConfig and copy to [config.js](https://github.com/yuenci/Firebase-Api-Encapsulation/blob/master/JavaScript%20version/scripts/config.js)

3. import them to your script file:
```js
import { FBAuth } from "./scripts/authHandler.js";
```

4. Init Fairbase object:
```js
let storage = new FBStorage();
```

5. Configure Fairbase object: 
```js
const fbAuth = new FBAuth(); 
fbStore.debug = false;
```

6. Call Fairbase object methods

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
