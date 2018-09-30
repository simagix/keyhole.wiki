MongoDB 3.6 introduces a DNS-constructed seed list. Using DNS to construct the available servers list allows more flexibility of deployment and the ability to change the servers in rotation without reconfiguring clients.

Atlas provides connection example, for example for login "user", as follows:

```
mongo "mongodb+srv://cluster0-v7due.gcp.mongodb.net/test" --username user
Enter password:
```

To connect using keyhole, place "user" as part of connection string as below:

```
keyhole --info "mongodb+srv://user@cluster0-v7due.gcp.mongodb.net/test"
Enter Password:
```

or include the "password":

```
keyhole --info "mongodb+srv://user:password@cluster0-v7due.gcp.mongodb.net/test"
```

Use *keyhole* to monitor an Atlas cluster, do

```
keyhole --monitor "mongodb+srv://user:password@cluster0-v7due.gcp.mongodb.net/test"
```
