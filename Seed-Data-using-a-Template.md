# Seed Data
keyhole can read a sample document and generate dummy data.  Here is an example.

## Create a Template
```
mongo --quiet mongodb://localhost/keyhole --eval 'db.favorites.findOne()' > /tmp/template.json
```

## Seed Data
```
keyhole --seed --total 10000 --file /tmp/template.json --collection xyz mongodb://localhost/keyhole
```