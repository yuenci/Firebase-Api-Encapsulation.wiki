# Concept

## Data Model

![structure-data](https://github.com/yuenci/Firebase-Api-Encapsulation/blob/master/README/structure-data.png)

https://firebase.google.com/docs/firestore/data-model

## Documents

A complete storage object, a complete JSON object

Similar to a row in table

```js
alovelace = {
    first : "Ada",
    last : "Lovelace",
    born : 1815
}
```

## Collections

A collection of JSON objects

Similar to a data TABLE

```js
users = {
	alovelace = {
        first : "Ada",
        last : "Lovelace",
        born : 1815
},
    alovelace : {
        first : "Ada",
        last : "Lovelace",
        born : 1815
    }
}
```

# Firestore API Encapsulation

## JavaScript Version

### Prerequisites

1. copy [storeHandle.js](./JavaScript%20version/storeHandle.js), [storageHandle.js](./JavaScript%20version/storageHandle.js) and [config.js](./JavaScript%20version/config.js) to your project

2. Go to [firbase console](https://console.firebase.google.com/) find your firebaseConfig and copy to [config.js](./JavaScript%20version/config.js)

![image](https://user-images.githubusercontent.com/33682384/210493388-666dddb8-1195-4c00-bdc2-53c88a719291.png)

3. import them to your script file:
```js
import { FBStore } from "./storageHandle.js";
import { FBStorage } from "./storageHandle.js"
```
4. Init Fairbase object:
```js
// for  Cloud Firestore service
const fbStore = new FBStore();

// for Firestore Storage service
const fbStorage = new FBStorage();
```

5. Configure Fairbase object:
```js
const fbStore = new FBStore();
fbStore.isMerge = true;
fbStore.debug = false;
```
6. Call Fairbase object methods
```js
const fbStore = new FBStore();

const user = {
    name: "innis",
    password: "123456"
};

fbStore.write("users", user);

```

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

#### Array
```js
fbStore.addArrayElement("users","Innis","tags","coding").then((res) => {}
    if(res) console.log("done)
)

fbStore.removeArrayElement("users","Innis","tags","coding").then((res) => {}
    if(res) console.log("done)
)

```


## Python Version
