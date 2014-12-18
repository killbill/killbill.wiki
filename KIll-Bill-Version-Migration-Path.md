# Moving from 0.12.x -> 0.13.x

## Database Changes

Commit `76d1b721793a031de7d32f77b18c2bfa8690c3b9`
````
Table tenant_kvs:
tenant_key varchar(64) -> varchar(256)
tenant_value varchar(1024) -> mediumtext
```
