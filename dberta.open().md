#### Syntax

`dberta.open(dbName, schema)`

#### Parameters

##### _dbName_

The name of the database.

##### _schema_

A common javascript object with version numbers as keys and objects as values to define the stores and indices in this database. 

#### Return value

A Promise that resolves to a database connection.

#### Exceptions

#### Description

#### Examples

```javascript
const berta = await dberta.open('my-berta-db', {
    3: {
        user: "@id3, firstname, lastname",
        events: "@id, date, title"
    },
    2: {
        user: "@id2, firstname, age, firstname+age"
    },
    1: {
        user: "@id1, firstname, age, firstname+age"
    }
});
```