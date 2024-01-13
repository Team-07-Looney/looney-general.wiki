Preface: If you are on this page thank you, we really need unit tests :) 

***

# Setting up testing of a microservice
## Packages
In order to get unit testing within our project we need to install the npm package `jest`. More about `jest` you can learn [here](https://jestjs.io/docs/getting-started).
But in order to install jest, navigate to the code directory of the microservice where the package.json and package-lock.json reside and run
```
npm install jest
```

## NPM Command
In order to run a test, you need to get jest running. Create a custom command in the `package.json` file (within 'scripts') that will run jest:
```
"scripts": {
    "dev": "./node_modules/nodemon/bin/nodemon.js start.js",
    "dev win": "./node_modules/.bin/nodemon start.js",
    "test": "NODE_ENV=test node --experimental-vm-modules node_modules/jest/bin/jest.js"
  },
```
As you see it sets the node environment to a test one (this will be needed in a bit) and runs node --experimental-vm-modules which allows the using of import/export instead of require for jest.
> require uses module. exports , which is the "old" (but still valid) syntax for exporting a module, which can be anything we want, an object, a string, etc. import uses both, ie, you can use module. exports and export , and it allows you to export various pieces of code more or less like module.

## Jest Configuration
### `package.json`
While you still have the `package.json` file open add the following script just bellow your `scripts`.
```
  "jest": {
    "transform": {},
    "setupFiles": [
      "./tests/test-setup.js"
    ]
  },
```
As you can see it refers to a test-setup file that is yet to be created.
## `test-setup.js`
Create a folder within the root folder of the microservice (so where the `package.json`) is called `tests`. In that folder then create a file named `test-setup.js`. Add the code bellow to the setup:
```
import { jest } from '@jest/globals';

global.jest = jest;
```
## Database setup
Since we don't want the records of the database to be in any shape or form editted while we are running the tests, when testing, we use in memory database. In order to set up the database to support it there are a couple of steps:
1. Go to the `database.js` file
2. Add the following line of code bellow your DBSOURCE var
```
// Only testing database, DO NOT USE IN ANYTHING BUT JEST
let testingDatabase = new sqlite3.Database(":memory:");
```
3. Write this function in the file
```
/**
 * USED ONLY FOR TESTING WITH JEST
 * Refreshes the in memory database to allow fresh db every time
 * a new test is ran
 * @returns the testing database
 */
export async function refreshTestingDatabase() {
  return new Promise(async (resolve) => {
    testingDatabase = new sqlite3.Database(":memory:");
    await createTable(testingDatabase);

    resolve(testingDatabase);
  });
}
```
_**Don't copy paste blindly, if the database doesn't have a centralized command that creates all tables, await the creation of the tables one by one**_

4. Does this piece of code look familiar? 
```
export async function openDatabaseConnection() {
  return new Promise(async (resolve, reject) => {
    const db = new sqlite3.Database(DBSOURCE, (err) => {
      if (err) {
        console.error(err.message);
        reject(err.message);
      }
...
```
As you can see it is the opening of the database connection. In order to trick when we are testing to not write in the actual db but in the memory one we need to put this as the first thing within the promise.
```
    // Not the cleanest solution but works - NODE_ENV is set by npm test - refer to package.json
    if (process.env.NODE_ENV === 'test') {
      await createTable(testingDatabase);
      resolve(testingDatabase);
    }
```
So then in the end it will looks something like that
```
export async function openDatabaseConnection() {
  return new Promise(async (resolve, reject) => {

    // Not the cleanest solution but works - NODE_ENV is set by npm test - refer to package.json
    if (process.env.NODE_ENV === 'test') {
      await createTable(testingDatabase);
      resolve(testingDatabase);
    }

    const db = new sqlite3.Database(DBSOURCE, (err) => {
      if (err) {
        console.error(err.message);
        reject(err.message);
      }
```
**AGAIN: Don't follow too blindly, check all the tables that need to be created if they are indeed created and called to get created!**

With this the set up of the tests should be done. Now onto writing the actual tests.

# Writing tests
## Testing the `database.js`
Within the `tests` directory we created that contains the `test-setup.js`, create a folder for database - Basically match the structure of the microservice - we have folder database, we have folder controller. Keep it the same way. 

There are not a lot of things to be tested of the `database.js` - refer for example to the usersmicroservice tests to check the what's been tested but an example is
```
import { openDatabaseConnection, closeDatabaseConnection, createTable, refreshTestingDatabase } from "../../database/database";
import sqlite3 from "sqlite3";

describe('database connection opening', () => {
  test('successful opening a database connection and existence of users table', async () => {
    // Arrange
    await refreshTestingDatabase();

    // Act
    const db = await openDatabaseConnection();

    // Assert
    expect(db).toBeInstanceOf(sqlite3.Database);

    db.get("SELECT count(*) AS tableUsersExists FROM sqlite_master WHERE type='table' AND name='users'", (err, row) => {
      expect(row.tableUsersExists).toBe(1);
    });
  });
});
```
Importing all necessary function, describing the thing tested, what the test is. Then within the test itself use the AAA - Arrange, Act, Assert. Check jest documentation for different kind of asserts.

Look out for the refreshing of the testing database - refreshTestingDatabase() function is the one that we added previously to the `database.js` file in order to update our testing environment. Use it before each test ran - no matter what you are testing (controller, adapter, database) - if it needs a fresh database, use it. 

## Testing adapter
With the adapter the testing is quite straightforward, given the example bellow
```
import { createNewUser, getAllUsers, getUserBy } from "../../database/adapter";
import { openDatabaseConnection, closeDatabaseConnection, refreshTestingDatabase } from "../../database/database";

describe("getting all users from the database", () => {
  test("successfully retrieve all users in the database", async () => {
    // Arrange
    let db = await refreshTestingDatabase();

    const insertData = [
      { username: 'John Doe', email: 'john@looney.nl', password: '123' },
      { username: 'Jane Doe', email: 'jane@looney.nl', password: '456' },
    ];

    await Promise.all(insertData.map(async (user) => {
      const { username, email, password } = user;
      const query = `INSERT INTO users (username, email, password) VALUES ('${username}', '${email}', '${password}')`;
      await db.run(query);
    }));

    // Act
    const users = await getAllUsers();

    // Assert
    expect(users.length).toBe(insertData.length);
  });
});
```

Within the Arrange part of the test I refresh my database and add two new users into the database.

In the act part I get the response from the function I am testing.

In the assert I just tested if the database indeed contains the two records I just inserted. The testing can be more detail like matching records and others.

## Testing Controller
Controller is probably the least enjoyable one to test impo.

You need to first declare the `mockResponse()` function that goes like
```
/**
 * Creates a mock response for the controller
 * @returns the mock response
 */
function mockResponse() {
  const res = {};
  res.status = jest.fn().mockReturnValue(res);
  res.json = jest.fn().mockReturnValue(res);
  res.send = jest.fn().mockReturnValue(res);
  return res;
};
```

Let's roll with the example below.
```
import { getUsers } from "../../controllers/userController";
import { refreshTestingDatabase } from "../../database/database";

describe("get all users controller", () => {
  test('should retrieve all users from the database', async () => {
    // Arrange
    let db = await refreshTestingDatabase();
    const insertData = [
      { username: 'John Doe', email: 'john@looney.nl', password: '123' },
      { username: 'Jane Doe', email: 'jane@looney.nl', password: '456' },
    ];
    await Promise.all(insertData.map(async (user) => {
      const { username, email, password } = user;
      const query = `INSERT INTO users (username, email, password) VALUES ('${username}', '${email}', '${password}')`;
      await db.run(query);
    }));

    const req = {};
    const res = mockResponse();
    const next = jest.fn();

    // Act
    await getUsers(req, res, next);
    const responseData = res.send.mock.calls[0][0];
    console.log(responseData);

    // Assert
    expect(res.status).toHaveBeenCalledWith(200);
    expect(responseData.data.length).toEqual(2);
  });
});
```
Import the controller and the method tested, import the refresh database functionality. Arrange what you need in the database until the moment of arranging `req`, `res` and `next` - they should probably stay the same no matter your testing. 

To get the json data that the controller returns you need to get it like:
```
const responseData = res.send.mock.calls[0][0];
```