NOTE ---- PLEASE DO NOT USE RELEASE 3.0d - 3.0e WILL BE RELEASED SOON

# MongoDB plugin for TbUtil

*Last updated: 22 Aug 2022*

---

The mongodb plugin provides access to a core subset of the mongodb API for TbUtil and TbScript.

This document lists the methods provided by the plugin and references the matching entries in the GO language module documents.

The plugin works on all 64bit tbutil platforms, namely: Linux, Darwin/MAC and Windows

In the documentation below, the following names are used to denote the object type against which the methods are called...

| Type   | Description |
| ------ | ----------- |
| P      | The loaded plugin. |
| C      | Client connection. |
| DB     | A database. |
| COLL   | A document collection. |
| CSR    | A collection cursor. |

The process of connecting to a MongoDB service involves loading the plugin and calling the "open" method, like this...

```
var P = plugin("mongodb-plugin");
var C = P.open("mongodb://localhost:27017", 5);
```

Here is a simple example of counting the documents in collection "collection1" in database "testdb"...

```
var P = plugin("mongodb-plugin");
var C = P.open("mongodb://localhost:27017", 5);
var n = C.database("testdb").collection("collection1").countDocuments({});
C.close();
P.shutdown();
```

## Options

Many of the functions listed below take an optional options" argument. If specified, it should be an object containing a subset of the following fields (depending on which options the function understands). Fields that are not understood by the function are silently ignored.

| Field     | Type |
| --------- | ---- |
| collation | JS object containing collation options (see below) |
| limit     | Integer |
| many      | boolean |
| ordered   | boolean |
| projection | JS object containing projection document |
| skip      | Integer |
| sort      | JS object document |
| upsert    | boolean |

If the collation field is specified, it must refer to a sub-object with the following optional fields..

| Field           | Type   | Description |
| --------------- | ------ | ----------- |
| locale          | string | The locale |
| caseLevel       | bool   | The case level |
| caseFirst       | string | The case ordering |
| strength        | int    | The number of comparision levels to use |
| numericOrdering | bool   | Whether to order numbers based on numerical order and not collation order |
| alternate       | string | Whether spaces and punctuation are considered base characters |
| maxVariable     | string | Which characters are affected by alternate: "shifted" |
| normalization   | bool   | Causes text to be normalized into Unicode NFD |
| backwards       | bool   | Causes secondary differences to be considered in reverse order, as it is done in the French language |


---

## P: Plugin Object

A plugin object is created using the `plugin` function as shown above.

### P.open(url, timeout) -> C

`open` creates a new Client and then initializes it using the Connect method. It then checks the status of the connection by using the "Ping" API method. If the URL is invalid or the "Ping" test fails then an error will be thrown.

Options (such as authentication) can be specified using URL options. See https://www.mongodb.com/docs/manual/reference/connection-string/ for details.

The function returns a client session object (C) which exports the methods `database` and `close` (see below).


### P.shutdown()

The `shutdown` method shuts the plugin down and cleans up all system resources it used. 

---

## C: Client Object

A client object can be created using the `P.open(...)` method described above, and refers to an open client connect to the MongoDB server. It supports the following methods..

### C.database(name) -> DB

Returns a reference for the named database.

### C.close()

Closes the client connection with the MongoDB server.

---

## DB: Database Object

A database object is created using the `C.database(...)` method described above, and refers to a named MongoDB database. It supports the following methods..

### DB.collection(name) -> COLL

Returns a reference for the named collection in the database.


### DB.drop()

Drop drops the database on the server. This method ignores "namespace not found" errors so it is safe to drop a database that does not exist on the server.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Database.Drop

### DB.listCollectionNames(filter)

ListCollectionNames returns a list containing the names of the collections in the database.

The filter parameter must be a document containing query operators and can be used to select which collections are included in the result. It cannot be nil. An empty document (e.g. {}) should be used to include all collections.

---

## COLL: Collection Object

A collection object is created using the `DB.collection(...)` method described above and refers to a named collection in the MongoDB database. It supports the following methods..

### COLL.aggregate(pipeline [, options])

### COLL.countDocuments(filter [, options])

CountDocuments returns the number of documents in the collection. For a fast count of the documents in the collection, see the EstimatedDocumentCount method.

If the `filter` parameter is omitted (or null) then the `EstimatedDocumentCount` function is used. If `filter` is a JS object then it must be a document and can be used to select which documents contribute to the count. In this case the `CountDocuments` function is used. An empty document should be used to count all documents in the collection. This will result in a full collection scan.

See:
- https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.EstimatedDocumentCount
- https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.CountDocuments


### COLL.delete(filter [, options])

If `options.many` is true, then this method resolves to the `DeleteMany` API call, otherwise it resolves to `DeleteOne`.

See:
- https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.DeleteMany
- https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.DeleteOne


### COLL.drop()

Drop drops the collection on the server. This method ignores "namespace not found" errors so it is safe to drop a collection that does not exist on the server.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.Drop


### COLL.find(filter, [options]) -> CSR

Find finds documents that match the filter and returns a cursor that you can use to traverse them.

The `filter` parameter must be a document containing query operators and can be used to select which documents are included in the result. It cannot be nil. An empty document should be used to include all documents.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.Find


### COLL.findOne(filter [, options])

FindOne returns a single document in the collection that matches the filter.

The `filter` parameter must be a document containing query operators and can be used to select the document to be returned. It cannot be nil. If the filter does not match any documents an error will be throw. If the filter matches multiple documents, one will be selected from the matched set.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.FindOne


### COLL.findOneAndDelete(filter [, options])

FindOneAndDelete deletes at most one document in the collection. and returns the document as it appeared before deletion.

The `filter` parameter must be a document containing query operators and can be used to select the document to be deleted. It cannot be nil. If the filter does not match any documents an error will be thrown. If the filter matches multiple documents, one will be selected from the matched set.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.FindOneAndDelete


### COLL.findOneAndReplace(filter, doc [, options])

FindOneAndReplace replaces at most one document in the collection and returns the document as it appeared before replacement.

The `filter` parameter must be a document containing query operators and can be used to select the document to be replaced. It cannot be nil. If the filter does not match any documents an error will be throw. If the filter matches multiple documents, one will be selected from the matched set.

The `doc` parameter must be a document that will be used to replace the selected document. It cannot be nil and cannot contain any update operators.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.FindOneAndReplace


### COLL.findOneAndUpdate(filter, updates [, options])

FindOneAndUpdate updates at most one document in the collection and returns the document as it appeared before updating.

The `filter` parameter must be a document containing query operators and can be used to select the document to be updated. It cannot be nil. If the filter does not match any documents an error will be thrown. If the filter matches multiple documents, one will be selected from the matched set.

The `updates` parameter must be a document containing update operators and can be used to specify the modifications to be made to the selected document. It cannot be nil or empty.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.FindOneAndUpdate


### COLL.insertMany(docsArray)

InsertMany inserts multiple documents into the collection. If write errors occur during the operation (e.g. duplicate key error), this method throws an error.

The `docsArray` parameter must be an array of documents to insert. The array cannot be nil or empty. The elements must all be non-nil. For any document that does not have an `_id` field, one will be added automatically. The original document will not be modified.

The call returns an array of the `_id` values for the inserted documents.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.InsertMany


### COLL.insertOne(doc)

InsertOne inserts a single document into the collection.

The `doc` parameter must be the document to be inserted. It cannot be nil. If the document does not have an `_id` field, one will be added automatically. The original document will not be modified.

The call returns the ID of the inserted document.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Collection.InsertOne


### COL.replace(filter, doc [, options])


### COL.update(filter, update [, options])


---

## CSR: Cursor Object

A cursor object represents a position in the results of executing a `COLL.find()` or similar query. It allows records to be retrieved and decoded, one at a time.

### CSR.all()

All iterates the cursor and decodes each document into the returned results. This method will close the cursor after retrieving all documents. If the cursor has been iterated, any previously iterated documents will not be included in results.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Cursor.All


### CSR.close()

Close closes this cursor. Next and TryNext must not be called after Close has been called. Close is idempotent. After the first call, any subsequent calls will not change the state.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Cursor.Close


### CSR.decode()

Decode will unmarshal the current document and return the result as a JSON object.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Cursor.Decode


### CSR.next()

Next gets the next document for this cursor. It returns true if there were no errors and the cursor has not been exhausted.

Next blocks until a document is available, an error occurs, or the timeout expires. In an error case, Next will return false.

If Next returns false, subsequent calls will also return false.

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Cursor.Next


### CSR.remainingBatchLength()

See: https://pkg.go.dev/go.mongodb.org/mongo-driver/mongo#Cursor.RemainingBatchLength
