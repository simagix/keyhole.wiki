# List All Indexes and Usages
*Keyhole* can print all indexes and their usages of collections of a database.  This is useful to evaluate redundant and/or unused indexes of a collection.  Below is an example.

```
$ keyhole --index mongodb://localhost/keyhole

keyhole.cars:
  { _id: 1 }
	host: keyhole-shard-00-00-jgtm2.mongodb.net:27017, ops: 0, since: "2018-12-18T19:26:56.775Z"
x { color: -1 }
	host: keyhole-shard-00-00-jgtm2.mongodb.net:27017, ops: 0, since: "2018-12-18T19:28:07.97Z"
x { color: 1 }
	host: keyhole-shard-00-00-jgtm2.mongodb.net:27017, ops: 0, since: "2018-12-18T19:28:01.335Z"
x { color: 1, style: -1 }
	host: keyhole-shard-00-00-jgtm2.mongodb.net:27017, ops: 1, since: "2018-12-18T19:28:26.188Z"
? { color: 1, style: 1 }
	host: keyhole-shard-00-00-jgtm2.mongodb.net:27017, ops: 0, since: "2018-12-18T19:28:23.351Z"
  { filters.k: 1, filters.v: 1 }
	host: keyhole-shard-00-00-jgtm2.mongodb.net:27017, ops: 1, since: "2018-12-18T19:26:56.78Z"
```

Indexes to be reviewed, due to no usage, are in <span style="color:Yellow">yellow</span> with a lead '?'.  Duplicated indexes, which can be removed, are in <span style="color:Red">red</span> with a lead 'x'.