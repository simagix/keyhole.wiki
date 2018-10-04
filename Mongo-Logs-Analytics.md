*Keyhole* can identify slow operations and queries with collections scans by analyzing a log file, either plain or gzip compressed.  Run *keyhole* command with a `--loginfo` flag and it will display average execution time by query patterns and sorted by execution in descending order.

## Usage
```
keyhole --loginfo logfile[.gz] [--collscan] [--verbose]
```

## Examples
```
keyhole --loginfo /var/log/mongodb/mongod.log.2018-06-07T11-08-32.gz
```

With `--collscan` flag, *keyhole* only prints those with *COLLSCAN*.

```
keyhole --loginfo /var/log/mongodb/mongod.log.2018-06-07T11-08-32.gz --collscan
```

With `--verbose` flag, *keyhole* prints indexes associated with each query.

```
keyhole --loginfo /var/log/mongodb/mongod.log.2018-06-07T11-08-32.gz --verbose
```

[Sample outputs](https://github.com/simagix/keyhole/blob/master/LOGINFO.md)