*Keyhole* can identify slow operations and queries with collections scans by analyzing a log file, either plain or gzip compressed.  Run *keyhole* command with a `--loginfo` flag and it will display average execution time by query patterns and sorted by execution in descending order.

## Usage
```
keyhole --loginfo [--collscan] [-v] [--regex {regular expression}] logfile[.gz] [more log files]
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
1.1m => 2018-05-18T22:20:29.908+0000 I WRITE    [conn1800195] remove taterstore.taterCache query: { created: { $lte: new Date(1526638764984) } } planSummary: IXSCAN { created: 1 } keysExamined:802060 docsExamined:802060 ndeleted:802060 keysDeleted:2406180 numYields:6589 locks:{ Global: { acquireCount: { r: 808650, w: 808650 } }, Database: { acquireCount: { w: 808650 } }, Collection: { acquireCount: { w: 6590 } }, Metadata: { acquireCount: { w: 802060 } }, oplog: { acquireCount: { w: 802060 } } } 64897ms
2.2m => 2018-05-19T05:17:16.500+0000 I COMMAND  [conn3733114] command taterstore.user command: count { count: "user", query: { $or: [ { createdDate: { $gte: new Date(1526601600000), $lt: new Date(1526688000000) } }, { deletedDate: { $gte: new Date(1526601600000), $lt: new Date(1526688000000) } } ] } } planSummary: COLLSCAN keysExamined:0 docsExamined:13478875 numYields:105826 reslen:104 locks:{ Global: { acquireCount: { r: 211654 } }, Database: { acquireCount: { r: 105827 } }, Collection: { acquireCount: { r: 105827 } } } protocol:op_query 134277ms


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
|find                  281      450      7 taterstore.schedule               {index:1, displayType:1, platform:1, feedVersion:1}           |
|...index: { index: 1, displayType: 1, platform: 1 }                                                                                       |
|remove                278     1389     24 taterstore.seriesSubscription     {userId:1, seriesId:1}                                        |
|...index: { userId: 1, seriesId: 1 }                                                                                                      |
|find                  276      470     10 taterstore.manifestoResponse      {titleId:1, adsAssetId:1}, sort: {timestampMillis:1}          |
|...index: { titleId: 1, adsAssetId: 1, encodingType: 1, timestampMillis: -1 }                                                             |
|find      COLLSCAN    273      399      2 taterstore.dashLinearMediaInfo    {}                                                            |
|find                  271      271      1 taterstore.fairplayKey            {assetId:1}                                                   |
|...index: { assetId: 1 }                                                                                                                  |
|find                  264     2792    364 taterstore.myList                 {tveUserId:1}, sort: {orderNumber:1}                          |
|...index: { tveUserId: 1, titleId: 1 }                                                                                                    |
|update                261     1329    288 taterstore.user                   {userId:1, devices: {$elemMatch: {deviceId:1}}}               |
|...index: { userId: 1, deleted: 1 }                                                                                                       |
|remove                260     2995    821 taterstore.recentlyWatched        {tveUserId:1, titleId:1}                                      |
|...index: { tveUserId: 1, titleId: 1 }                                                                                                    |
|find                  255     2594   2989 taterstore.recentlyWatched        {tveUserId:1, titleId: {$in: [... ]}}, sort: {updated:1}      |
|...index: { tveUserId: 1, titleId: 1 }                                                                                                    |
|find                  255     2087   1492 taterstore.recentlyWatched        {tveUserId:1, titleId:1}                                      |
|...index: { tveUserId: 1, titleId: 1 }                                                                                                    |
|getMore               254     3930    499 taterstore.recentlyWatched        {tveUserId:1}                                                 |
|...index: { tveUserId: 1, updated: -1 }                                                                                                   |
|find                  254     3661   5578 taterstore.recentlyWatched        {tveUserId:1}, sort: {updated:1}                              |
|...index: { tveUserId: 1, updated: -1 }                                                                                                   |
|remove                253      275      2 taterstore.user                   {_id:1}                                                       |
|...index: IDHACK                                                                                                                          |
|find                  250     2041    266 taterstore.user                   {userNameLower:1, deleted:1}                                  |
|...index: { userNameLower: 1 }                                                                                                            |
|update                249     2170    450 taterstore.myList                 {_id:1}                                                       |
|...index: IDHACK                                                                                                                          |
|find                  247     4150    899 taterstore.recentlyWatched        {tveUserId:1, seriesId:1}, sort: {updated:1}                  |
|...index: { tveUserId: 1, seriesId: 1 }                                                                                                   |
|update                246     2112   4698 taterstore.user                   {userId:1}                                                    |
|...index: { userId: 1, deleted: 1 }                                                                                                       |
|update                241     1155     15 taterstore.user                   {userId:1, porku.statusLastChecked: {$lt:1}}                  |
|...index: { userId: 1, deleted: 1 }                                                                                                       |
|find                  240      240      1 taterstore.menu                   {displayType:1, platform:1, feedVersion:1}                    |
|...index: { platform: 1, displayType: 1 }                                                                                                 |
|find                  239      525    358 taterstore.user                   {userId:1, deleted: {$ne:1}}                                  |
|...index: { userId: 1, deleted: 1 }                                                                                                       |
|find                  239     2039    322 taterstore.user                   {devices: {$elemMatch: {ltlTokens.seriesId:1}}, deleted:      |
|                                                                             {$ne:1}}                                                     |
|                                                                             {$ne:1}}                                                     |
|...index: { devices.ltlTokens.seriesId: 1 }                                                                                               |
|find                  237     2084    577 taterstore.user                   {_id:1}                                                       |
|...index: IDHACK                                                                                                                          |
|update                235     2109   2705 taterstore.user                   {devices: {$elemMatch: {deviceId:1, deviceStatus:1}},         |
|                                                                             userId: {$ne:1}}                                             |
|                                                                             userId: {$ne:1}}                                             |
|...index: { devices.deviceId: 1, devices.deviceStatus: 1, deleted: 1 }                                                                    |
|update                233     3609   6526 taterstore.recentlyWatched        {tveUserId:1, titleId:1}                                      |
|...index: { tveUserId: 1, titleId: 1 }                                                                                                    |
|find                  232     1443     63 t*erstore.subscriptionTransaction {tveUserId:1, transactionType:1}                              |
|...index: { tveUserId: 1 }                                                                                                                |
|getMore               222      283      9 taterstore.user                   {porku.lastStatus: {$in: [... ]}, porku.expirationDate:       |
|                                                                             {$lte:1}}                                                    |
|                                                                             {$lte:1}}                                                    |
|...index: { porku.lastStatus: 1, porku.expirationDate: 1 }                                                                                |
|find                  220     2076    505 taterstore.user                   {ursRegId:1, deleted:1}                                       |
|...index: { ursRegId: 1 }                                                                                                                 |
|find                  215     2085   2389 taterstore.resumeWatching         {userId:1}                                                    |
|...index: { userId: 1 }                                                                                                                   |
|update                215     1914    164 taterstore.biSubscriptionSummary  {tveUserId:1}                                                 |
|...index: { tveUserId: 1 }                                                                                                                |
|find                  207     2069    473 taterstore.user                   {msoUserId:1, mso:1}                                          |
|...index: { msoUserId: 1, mso: 1 }                                                                                                        |
|count                 205     1964    485 taterstore.user                   {msoHouseholdId:1, mso:1, deleted:1}                          |
|...index: COUNT_SCAN                                                                                                                      |
|find                  202     2048    373 taterstore.myList                 {tveUserId:1, titleExpiry: {$gt:1}}, sort: {orderNumber:1}    |
|...index: { tveUserId: 1, titleExpiry: 1, orderNumber: 1 }                                                                                |
|update                202     2077    298 taterstore.user                   {tveUserId:1, devices: {$elemMatch: {deviceId:1,              |
|                                                                             ltlTokens.seriesId:1}}}                                      |
|                                                                             ltlTokens.seriesId:1}}}                                      |
|...index: { tveUserId: 1 }                                                                                                                |
|count                 199     2035    304 taterstore.myList                 {tveUserId:1, titleId:1, titleExpiry: {$gt:1}}                |
|...index: { tveUserId: 1, titleId: 1 }                                                                                                    |
|find                  190      925     79 taterstore.user                   {porku.customerId:1}                                          |
|...index: { porku.customerId: 1 }                                                                                                         |
|update                186     2051   1043 t*erstore.subscriptionTransaction {tveUserId:1, transactionType:1, date:1}                      |
|...index: { date: -1 }                                                                                                                    |
|find                  184      996     38 taterstore.user                   {deleted:1, userProfile.emailAddress:1}                       |
|...index: { userProfile.emailAddress: 1 }                                                                                                 |
|find                  183     2081    149 taterstore.user                   {hamdroid.purchaseToken:1}                                    |
|...index: { hamdroid.purchaseToken: 1 }                                                                                                   |
|find                  181      630     14 taterstore.user                   {scrapple.originalTransactionId:1}                            |
|...index: { scrapple.originalTransactionId: 1 }                                                                                           |
|find                  178      269      5 taterstore.homeFeed               {start: {$lt:1}, end: {$gt:1}, displayType:1, platform:1,     |
|                                                                             feedVersion:1}, sort: {created:1}                            |
|                                                                             feedVersion:1}, sort: {created:1}                            |
|...index: { platform: 1, displayType: 1, start: 1, end: 1, created: -1 }                                                                  |
|find      COLLSCAN    162      238      3 taterstore.paywall                {startDate: {$lte:1}, endDate: {$gte:1}}, sort: {weight:1}    |
|find                  158      212      2 taterstore.castingAuth            {token:1}                                                     |
|...index: { token: 1 }                                                                                                                    |
|getMore               142      153      2 taterstore.user                   {$or: [ {bacon.forceRequeryDate: {$lte:1}}, {$and: [          |
|                                                                            {bacon.subscriptionStatus: {$in: [... ]}},                    |
|                                                                            {bacon.subscriptionStatus: {$in: [... ]}},                    |
|                                                                            , {bacon.expirationDate: {$lte:1}} ]} ]}                      |
|                                                                            , {bacon.expirationDate: {$lte:1}} ]} ]}                      |
|...index: { bacon.subscriptionStatus: 1, bacon.expirationDate: 1 }                                                                        |
|find      COLLSCAN    140      142      3 taterstore.series                 {}, sort: {name:1}                                            |
|find                  134      138      3 taterstore.user                   {msoHouseholdId:1, accountType:1}                             |
|...index: { msoHouseholdId: 1, mso: 1, deleted: 1 }                                                                                       |
|find                  134      134      1 taterstore.series                 {seriesId:1}                                                  |
|...index: { seriesId: 1 }                                                                                                                 |
|find                  134      138      3 taterstore.user                   {spamazon.amazonUserId:1}                                     |
|...index: { spamazon.amazonUserId: 1 }                                                                                                    |
|update                132      132      1 t*erstore.subscriptionTransaction {tveUserId:1, gatewayTransactionId:1}                         |
|...index: { gatewayTransactionId: 1 }                                                                                                     |
|find                  132      264     16 taterstore.user                   {$and: [ {hamdroid.statusNextCheck: {$exists:1}},             |
|                                                                            {hamdroid.statusNextCheck: {$lte:1}}, {hamdroid.status:       |
|                                                                            {hamdroid.statusNextCheck: {$lte:1}}, {hamdroid.status:       |
|                                                                            : {$in: [... ]}} ]}                                           |
|                                                                            : {$in: [... ]}} ]}                                           |
|...index: { hamdroid.status: 1 }                                                                                                          |
|find                  131      133     10 taterstore.user                   {userProfile.emailAddress:1}                                  |
|...index: { userProfile.emailAddress: 1 }                                                                                                 |
|remove                130      130      1 taterstore.resumeWatching         {userId:1}                                                    |
|...index: { userId: 1 }                                                                                                                   |
|find                  130      130      1 taterstore.user                   {deleted:1, userNameLower:1}                                  |
|...index: { userNameLower: 1 }                                                                                                            |
|find                  128      138      8 taterstore.user                   {devices: {$elemMatch: {deviceId:1, deviceStatus:1}},         |
|                                                                             deleted: {$ne:1}}                                            |
|                                                                             deleted: {$ne:1}}                                            |
|...index: { devices.deviceId: 1, devices.deviceStatus: 1, deleted: 1 }                                                                    |
|find                  112      113      2 taterstore.user                   {$and: [ {spamazon.expirationDate: {$gt:1}},                  |
|                                                                            {spamazon.statusNextCheck: {$exists:1}},                      |
|                                                                            {spamazon.statusNextCheck: {$exists:1}},                      |
|                                                                            , {spamazon.statusNextCheck: {$lt:1}} ]}                      |
|                                                                            , {spamazon.statusNextCheck: {$lt:1}} ]}                      |
|...index: { spamazon.expirationDate: 1, spamazon.statusNextCheck: 1 }                                                                     |
+---------+--------+------+--------+------+---------------------------------+--------------------------------------------------------------+
```