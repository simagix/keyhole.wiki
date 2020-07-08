# Cluster Info and Sanity Check

Keyhole with `--info` flag collects cluster and storage information:

- Sharded cluster
- Replica set
- Standalone

## Usages

```
keyhole --info [-v|-vv] [--redact] <connection_string>
```

## Sanity Check

```
keyhole --info mongodb://...
```

**The command also displays total data and indexes sizes to help determine physical memory requirement from indexes and working set data size.**  Here is an example from a MongoDB Atlas cluster.

```
{
  "cluster": "replica",
  "host": "keyhole-shard-00-00-jgtm2.mongodb.net:27017",
  "process": "mongod",
  "version": "4.0.4",
  "sharding": {},
  "repl": {
    "electionId": "7fffffff0000000000000003",
    "hosts": [
      "keyhole-shard-00-00-jgtm2.mongodb.net:27017",
      "keyhole-shard-00-01-jgtm2.mongodb.net:27017",
      "keyhole-shard-00-02-jgtm2.mongodb.net:27017"
    ],
    "ismaster": true,
    "lastWrite": {
      "lastWriteDate": "2018-12-05T14:48:54Z",
      "majorityOpTime": {
        "t": 3,
        "ts": 6631521133856293000
      },
      "majorityWriteDate": "2018-12-05T14:48:54Z",
      "opTime": {
        "t": 3,
        "ts": 6631521133856293000
      }
    },
    "me": "keyhole-shard-00-00-jgtm2.mongodb.net:27017",
    "primary": "keyhole-shard-00-00-jgtm2.mongodb.net:27017",
    "rbid": 1,
    "secondary": false,
    "setName": "keyhole-shard-0",
    "setVersion": 1
  },
  "StorageSize": {
    "statsDetails": [
      {
        "dataSize": 0,
        "db": "admin",
        "indexSize": 0,
        "objects": 0
      },
      {
        "dataSize": 1913562,
        "db": "keyhole",
        "indexSize": 61440,
        "objects": 3111
      },
      {
        "dataSize": 0,
        "db": "local",
        "indexSize": 0,
        "objects": 0
      }
    ],
    "totalDataSize (MB)": 1,
    "totalIndexSize (MB)": 0
  }
}
```

## Cluster Information Collection

With `-v`, it collects a lot more info and output to a gzipped BSON file.  You can use [Maobi](https://hub.docker.com/repository/docker/simagix/maobi) to generate a report. For example:

```
keyhole -v --info mongodb://...
```

## Shard Distribution

For a sharded cluster, with `-vv`, Keyhole collects chunks information to create Shard Distribution information.  Note that, with thousands of chunks, collecting chunk sizes is a time consuming process and thus it's turned off by default when with `-v` flag.  A command example is as follows:

```
keyhole -vv --info mongodb://...
```

Alternatively, you can use the `--allinfo` to replace `-vv --info`.  They both collect chunks details for sharded clusters.

```
keyhole --allinfo mongodb://...
```

## Redaction

To avoid leaking PII and PHI information, you can redact the sample document collected by *Keyhole*.  For example:

```
keyhole -v --info -redact mongodb://...
```