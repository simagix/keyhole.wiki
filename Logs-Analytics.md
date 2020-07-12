# Logs Analytics

*Keyhole* can identify slow operations and queries with collections scans by analyzing a log file, either plain or gzip compressed.  Run *keyhole* command with a `--loginfo` flag and it will display average execution time by query patterns and sorted by execution in descending order.  

## Usage
```
keyhole --loginfo [--collscan] [-v] [--regex {regular expression}] [-redact] logfile[.gz] [more log files]
```

## Examples
```
keyhole --loginfo /var/log/mongodb/mongod.log.2018-06-07T11-08-32.gz
```

With `--collscan` flag, *keyhole* only prints those with *COLLSCAN*.

```
keyhole --loginfo --collscan /var/log/mongodb/mongod.log.2018-06-07T11-08-32.gz
```

With `-v` flag, *keyhole* prints indexes associated with each query.

```
keyhole --loginfo -v /var/log/mongodb/mongod.log.2018-06-07T11-08-32.gz
```
## Customer Regular Expression
For those forward logs to syslogd, you can still parse the logs by including a regular expression.  Below is an example:

```
keyhole --loginfo --regex '^.*\[(\S+)\]:\s+\[\w+\] (\w+) (\S+) \S+: (.*) (\d+)ms$' syslog.4.log.gz
```

Note that your case may use a different regular expression.

## Sample outputs

```
Ops slower than 1 minute:

+---------+--------+------+--------+------+---------------------------------+--------------------------------------------------------------+
| Command |COLLSCAN|avg ms| max ms | Count| Namespace                       | Query Pattern                                                |
|---------+--------+------+--------+------+---------------------------------+--------------------------------------------------------------|
|count     COLLSCAN   2.2m   134277      1 taterstore.user                   {$or: [ {createdDate: {$gte:1, $lt:1}}, {deletedDate:         |
|                                                                             {$gte:1, $lt:1}} ]}                                          |
|                                                                             {$gte:1, $lt:1}} ]}                                          |
|remove               1.1m    64897      1 taterstore.taterCache             {created: {$lte:1}}                                           |
|...index: { created: 1 }                                                                                                                  |
|find                 9.6s    12574     19 taterstore.user                   {$and: [ {spamazon.expirationDate: {$lte:1}},                 |
|                                                                            {spamazon.statusNextCheck: {$exists:1}},                      |
|                                                                            {spamazon.statusNextCheck: {$exists:1}},                      |
|                                                                            , {spamazon.statusNextCheck: {$lte:1}},                       |
|                                                                            , {spamazon.statusNextCheck: {$lte:1}},                       |
|                                                                             {spamazon.cancelled:1} ]}                                    |
|                                                                             {spamazon.cancelled:1} ]}                                    |
|...index: { spamazon.expirationDate: 1, spamazon.statusNextCheck: 1 }                                                                     |
|getMore              1.3s     1806     19 taterstore.user                   {$and: [ {hamdroid.statusNextCheck: {$exists:1}},             |
|                                                                            {hamdroid.statusNextCheck: {$lte:1}}, {hamdroid.status:       |
|                                                                            {hamdroid.statusNextCheck: {$lte:1}}, {hamdroid.status:       |
|                                                                            : {$in: [... ]}} ]}                                           |
|                                                                            : {$in: [... ]}} ]}                                           |
|...index: { hamdroid.status: 1 }                                                                                                          |
|remove                918     7936    289 taterstore.recentlyWatched        {tveUserId:1}                                                 |
|...index: { tveUserId: 1, titleId: 1 }                                                                                                    |
|remove                680      680      1 taterstore.activatingDevice       {device.deviceId:1}                                           |
|...index: { device.deviceId: 1 }                                                                                                          |
|getMore               629      906     20 taterstore.user                   {$and: [ {spamazon.expirationDate: {$gt:1}},                  |
|                                                                            {spamazon.statusNextCheck: {$exists:1}},                      |
|                                                                            {spamazon.statusNextCheck: {$exists:1}},                      |
|                                                                            , {spamazon.statusNextCheck: {$lt:1}} ]}                      |
|                                                                            , {spamazon.statusNextCheck: {$lt:1}} ]}                      |
|...index: { spamazon.expirationDate: 1, spamazon.statusNextCheck: 1 }                                                                     |
|find                  554      981      2 taterstore.seriesSubscription     {userId:1, seriesId:1}                                        |
|...index: { userId: 1, seriesId: 1 }                                                                                                      |
|remove                441     7631   2119 taterstore.recentlyWatched        {tveUserId:1, titleId: {$in: [... ]}}                         |
|...index: { tveUserId: 1, titleId: 1 }                                                                                                    |
|find                  401      401      1 taterstore.user                   {deleted:1, userProfile.firstnameLower:1,                     |
|                                                                             userProfile.lastnameLower:1}                                 |
|                                                                             userProfile.lastnameLower:1}                                 |
|...index: { userProfile.lastnameLower: 1, userProfile.firstnameLower: 1 }                                                                 |
|find                  398      480      2 taterstore.taterCache             {start: {$lt:1}, end: {$gt:1}, type:1, displayType:1,         |
|                                                                             platform:1, feedVersion:1}, sort: {created:1}                |
|                                                                             platform:1, feedVersion:1}, sort: {created:1}                |
|...index: { platform: 1, start: 1, end: 1 }                                                                                               |
|find                  388     2058     47 t*erstore.subscriptionTransaction {tveUserId:1}, sort: {date:1}                                 |
|...index: { tveUserId: 1 }                                                                                                                |
|find                  336     1841     43 taterstore.user                   {householdId:1, deleted: {$ne:1}}                             |
|...index: { householdId: 1, deleted: 1 }                                                                                                  |
|find                  322      322      1 taterstore.featuredEntries        {}, sort: {position:1}                                        |
|...index: { position: -1 }                                                                                                                |
|find                  303      504      7 taterstore.activatingDevice       {device.deviceId:1}, sort: {created:1}                        |
|...index: { device.deviceId: 1 }                                                                                                          |
+---------+--------+------+--------+------+---------------------------------+--------------------------------------------------------------+

Log info written to mongod-log.bson.gz
```

## Report Generating

Drag the output file, `mongod-log.bson.gz`, to [Maobi](https://hub.docker.com/repository/docker/simagix/maobi) to create an HTML report.