# Summary

# Database Changes

```
alter table accounts modify column email varchar(128) default null;
alter table accounts modify column name varchar(100) default null;
alter table accounts modify column first_name_length int default null;

alter table account_history modify column email varchar(128) default null;
alter table account_history modify column name varchar(100) default null;
alter table account_history modify column first_name_length int default null;
```

# EhCache Configuration Changes

N/A

# API Changes

## Plugin API Changes

## JAXRS Changes
