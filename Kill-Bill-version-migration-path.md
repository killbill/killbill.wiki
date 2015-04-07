# Moving from 0.12.x -> 0.13.x

The main changes regard the tenants tables, to better support multi-tenant environments.

## Database Changes

* Update Table tenant_kvs to update length of two fields -- see commits [76d1b72](https://github.com/killbill/killbill/commit/76d1b721793a031de7d32f77b18c2bfa8690c3b9) and [c0e86bd](https://github.com/killbill/killbill/commit/c0e86bda9abd4f2254943292e236d237e02ad020):

````
alter table tenant_kvs change tenant_key tenant_key varchar(255) not null;
alter table tenant_kvs change tenant_value tenant_value mediumtext not null;
```

* Create New Table `tenant_broadcasts` -- see commit [e75130b](https://github.com/killbill/killbill/commit/e75130bba3d1d10c1e60f656056f0cf84d623a6c):

````
CREATE TABLE tenant_broadcasts (
   record_id int(11) unsigned NOT NULL AUTO_INCREMENT,
   id char(36) NOT NULL,
   target_record_id int(11) unsigned,
   target_table_name varchar(50) NOT NULL,
   tenant_record_id int(11) unsigned NOT NULL,
   type varchar(64) NOT NULL,
   user_token char(36),
   created_date datetime NOT NULL,
   created_by varchar(50) NOT NULL,
   updated_date datetime DEFAULT NULL,
   updated_by varchar(50) DEFAULT NULL,
   PRIMARY KEY(record_id)
) /*! CHARACTER SET utf8 COLLATE utf8_bin */;
CREATE INDEX tenant_broadcasts_key ON tenant_broadcasts(tenant_record_id);
```

* Re-add the AUTO_INCREMENT to the bus_events_history, bus_ext_events_history tables (https://github.com/killbill/killbill-commons/commit/4b9b9fa439280fe2a9a1cc56b78df195a1f23a80)
```
ALTER TABLE bus_events_history CHANGE record_id record_id int(11) unsigned NOT NULL AUTO_INCREMENT;
ALTER TABLE bus_ext_events_history CHANGE record_id record_id int(11) unsigned NOT NULL AUTO_INCREMENT;
```
## EhCache Configuration Changes

We need to add new entries in the  file [ehcache.xml](https://github.com/killbill/killbill/blob/master/util/src/main/resources/ehcache.xml):

```
    <cache name="tenant-catalog"
           maxElementsInMemory="1000"
           maxElementsOnDisk="0"
           overflowToDisk="false"
           diskPersistent="false"
           memoryStoreEvictionPolicy="LFU"
           statistics="true"
            >
        <cacheEventListenerFactory
                class="org.killbill.billing.util.cache.ExpirationListenerFactory"
                properties=""/>
    </cache>

    <cache name="tenant-overdue-config"
           maxElementsInMemory="1000"
           maxElementsOnDisk="0"
           overflowToDisk="false"
           diskPersistent="false"
           memoryStoreEvictionPolicy="LFU"
           statistics="true"
            >
        <cacheEventListenerFactory
                class="org.killbill.billing.util.cache.ExpirationListenerFactory"
                properties=""/>
    </cache>

    <cache name="tenant-kv"
           maxElementsInMemory="1000"
           maxElementsOnDisk="0"
           overflowToDisk="false"
           diskPersistent="false"
           memoryStoreEvictionPolicy="LFU"
           statistics="true"
            >
        <cacheEventListenerFactory
                class="org.killbill.billing.util.cache.ExpirationListenerFactory"
                properties=""/>
    </cache>

    <cache name="overridden-plan"
           maxElementsInMemory="1000"
           maxElementsOnDisk="0"
           overflowToDisk="false"
           diskPersistent="false"
           memoryStoreEvictionPolicy="LFU"
           statistics="true"
            >
        <cacheEventListenerFactory
                class="org.killbill.billing.util.cache.ExpirationListenerFactory"
                properties=""/>
    </cache>   

```

## [API Changes](https://github.com/killbill/killbill-api/compare/215dfdf7a7804600823231c3f51dad41156cff97...HEAD)

TODO: Materialize Summary

## [Plugin API Changes](https://github.com/killbill/killbill-plugin-api/compare/246f1c9c08a91bfa1e1b6584e0a1e1fae0b5f4da...HEAD)

TODO: Materialize Summary

## Plugin config changes

No need to specify a `:database` section in plugin yaml configuration files, sane defaults will be set. Make sure to delete your current configuration to leverage performance tweaks.

## JAX-RS API changes

* `OverdueStateJson#daysBetweenPaymentRetries` is now an array instead of String