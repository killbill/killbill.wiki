# PostgreSQL setup

1. MocOS Setup [PostgreSQL](https://www.postgresql.org)

2. Create killbill role/pwd/database

```
root=# create USER killbill;
root=# \password killbill;
root=# CREATE DATABASE killbill WITH OWNER killbill;
```

3. Create KB schema

```
 > ./bin/db-helper -a create  --driver postgres -u killbill -p killbill 
```

4. Modify KB properties

```
org.killbill.dao.url=jdbc:postgresql://127.0.0.1:5432/killbill
org.killbill.dao.user=killbill
org.killbill.dao.password=killbill

org.killbill.billing.osgi.dao.url=jdbc:postgresql://127.0.0.1:5432/killbill
org.killbill.billing.osgi.dao.user=killbill
org.killbill.billing.osgi.dao.password=killbill
```

5. Connect to PostgreSQL
```
> psql -h 127.0.0.1 -U killbill -p 5432
```
