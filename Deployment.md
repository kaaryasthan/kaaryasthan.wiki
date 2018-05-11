# Deployment

- https://www.codementor.io/engineerapart/getting-started-with-postgresql-on-mac-osx-are8jcopb


Open `psql` as `postgresq user:

```
cd /tmp && sudo -u postgres psql

CREATE DATABASE dbname;

GRANT ALL PRIVILEGES ON DATABASE dbname TO dbuser;
```

Open bash as a different user:
```
sudo su -l www-data -s /bin/bash
```
