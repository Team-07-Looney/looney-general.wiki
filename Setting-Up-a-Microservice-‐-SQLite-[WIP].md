# Packages
Within the `code` directory of the microservice, run `npm install sqlite3` to get the npm package needed for the SQLite

# Directory
In order to create a database for the microservice to use, first within the code directory of the microservice create a new folder - database. In it we will keep all related to the database files

# Database

## Code
Since we will be creating a database with SQLite file, we can create a JavaScript file that will act as a module and be the connection with the database - either will be creating the database and/or exporting the database. The JS script file would look something like this:
```
import sqlite3 from 'sqlite3';

const DBSOURCE = "./database/db.sqlite"

export let db = new sqlite3.Database(DBSOURCE, (err) => {
  if (err) {
    console.error(err.message)
    throw err
  } else {
    console.log('Connected to the SQLite database.')

    db.run('CREATE TABLE table_name (column_name DATATYPE CONSTRAINTS)',
      (err) => {
        if (err) {
          console.error('Table table_name is already created');
        } else {
          let insert = 'INSERT INTO table_name (column_name) VALUES (?)';

          db.run(insert, [foo]);
          db.run(insert, [bar]);
        }
      });
  }
});
```

## Breakdown
`const DBSOURCE = "./database/db.sqlite"` - Set the path for sqlite

`CREATE TABLE table_name (column_name DATATYPE CONSTRAINTS)`- Make query for creating the table and its columns

Make query for inserting initial data for the table:
```
let insert = 'INSERT INTO table_name (column_name) VALUES (?)';

          db.run(insert, [foo]);
          db.run(insert, [bar]);
``` 
# Adapter
Again within the directory create a `adapter.js` file that can be used for sending queries to the database, so that in the controller only the adapter needs to be called instead of handling the query in there. An example of that `adapter.js` looks something like this:
```
import { db } from './database.js';

export async function getAllData() {
  return new Promise((resolve, reject) => {
    let sql = "SELECT * FROM table_name";
    let params = [];

    db.all(sql, params, (err, rows) => {
      if (err) {
        console.error(err);
        reject(err);
      } else {
        resolve(rows);
      }
    });
  });
}
```
`var sql = "SELECT * FROM table_name";` - Modify the query that it matches the function and the purpose

# Controller

In the controller, the function in the adapter can be called, for example:
```
import { getAllData } from '../database/adapter.js';

export async function getAll(req, res) {
  try {
    tempResponse.data = await getAllData();
    res.status(200).send(tempResponse);
  } catch (err) {
    next(err);
  }
}
```

# Ignoring the SQLite file
In order to not push the local SQLite generated files, so update the `.gitignore` file with *.sqlite