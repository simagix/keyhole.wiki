# List All Indexes and Usages
*Keyhole* can print all indexes and their usages of collections of a database.  This is useful to evaluate redundant and/or unused indexes of a collection.  Below is an example.

```
$ keyhole --index mongodb://localhost/keyhole

keyhole.cars:
  { color:-1 }                             ops: 0, since: "2018-08-01T15:00:29.927Z"
  { color:1 }                              ops: 3, since: "2018-08-01T15:00:29.927Z"
  { color:1, style:1 }                     ops: 0, since: "2018-08-01T15:00:29.927Z"
  { style:1 }                              ops: 0, since: "2018-08-01T15:00:29.927Z"
```

Note that the index `{ _id: 1 }` is ignore.  Include *-v* to print all indexes.

```
$ keyhole --index -v mongodb://localhost/keyhole 

keyhole.cars:
  { _id:1 }                                ops: 0, since: "2018-08-01T15:00:29.927Z"
  { color:-1 }                             ops: 0, since: "2018-08-01T15:00:29.927Z"
  { color:1 }                              ops: 3, since: "2018-08-01T15:00:29.927Z"
  { color:1, style:1 }                     ops: 0, since: "2018-08-01T15:00:29.927Z"
  { style:1 }                              ops: 0, since: "2018-08-01T15:00:29.927Z"
```

Without including database in the connection string, *keyhole* prints all indexes from **all databases** except admin, config, and local databases.

```
$ keyhole --index mongodb://localhost/
```

When authentication is enabled, to print all indexes usages, do

```
$ keyhole --index mongodb://user:password@localhost/?authSource=admin
```