# Summary

We provided some summary details of the changes in that [blog post](http://killbill.io/blog/kill-bill-0-14-0-released/).

# Database Changes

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

* Create new price_override catalog tables
(see commit https://github.com/killbill/killbill-commons/commit/add3c2e9f0b07c927784b3e90463731f31bef19d)

```
DROP TABLE IF EXISTS catalog_override_plan_definition;
CREATE TABLE catalog_override_plan_definition (
    record_id int(11) unsigned NOT NULL AUTO_INCREMENT,
    parent_plan_name varchar(255) NOT NULL,
    effective_date datetime NOT NULL,
    is_active bool DEFAULT 1,
    created_date datetime NOT NULL,
    created_by varchar(50) NOT NULL,
    tenant_record_id int(11) unsigned default null,
    PRIMARY KEY(record_id)
) /*! CHARACTER SET utf8 COLLATE utf8_bin */;
CREATE INDEX catalog_override_plan_definition_tenant_record_id ON catalog_override_plan_definition(tenant_record_id);


DROP TABLE IF EXISTS catalog_override_phase_definition;
CREATE TABLE catalog_override_phase_definition (
    record_id int(11) unsigned NOT NULL AUTO_INCREMENT,
    parent_phase_name varchar(255) NOT NULL,
    currency char(3) NOT NULL,
    fixed_price numeric(15,9) NULL,
    recurring_price numeric(15,9) NULL,
    effective_date datetime NOT NULL,
    created_date datetime NOT NULL,
    created_by varchar(50) NOT NULL,
    tenant_record_id int(11) unsigned default null,
    PRIMARY KEY(record_id)
) /*! CHARACTER SET utf8 COLLATE utf8_bin */;
CREATE INDEX catalog_override_phase_definition_idx ON catalog_override_phase_definition(tenant_record_id, parent_phase_name, currency);

DROP TABLE IF EXISTS catalog_override_plan_phase;
CREATE TABLE catalog_override_plan_phase (
    record_id int(11) unsigned NOT NULL AUTO_INCREMENT,
    phase_number tinyint(3) unsigned NOT NULL,
    phase_def_record_id int(11) unsigned NOT NULL,
    target_plan_def_record_id int(11) unsigned NOT NULL,
    created_date datetime NOT NULL,
    created_by varchar(50) NOT NULL,
    tenant_record_id int(11) unsigned default null,
    PRIMARY KEY(record_id)
) /*! CHARACTER SET utf8 COLLATE utf8_bin */;
CREATE INDEX catalog_override_plan_phase_idx ON catalog_override_plan_phase(tenant_record_id, phase_number, phase_def_record_id);
```

* Ability to add user, roles, permissions through API (Shiro JDBC)
(see commit https://github.com/killbill/killbill/commit/daf83d023d7af00ef9d239555e08a74181f3a77f)


```
DROP TABLE IF EXISTS users;
CREATE TABLE users (
    record_id int(11) unsigned NOT NULL AUTO_INCREMENT,
    username varchar(128) NULL,
    password varchar(128) NULL,
    password_salt varchar(128) NULL,
    is_active bool DEFAULT 1,
    created_date datetime NOT NULL,
    created_by varchar(50) NOT NULL,
    updated_date datetime DEFAULT NULL,
    updated_by varchar(50) DEFAULT NULL,
    PRIMARY KEY(record_id)
) /*! CHARACTER SET utf8 COLLATE utf8_bin */;
CREATE INDEX users_username ON users(username);


DROP TABLE IF EXISTS user_roles;
CREATE TABLE user_roles (
    record_id int(11) unsigned NOT NULL AUTO_INCREMENT,
    username varchar(128) NULL,
    role_name varchar(128) NULL,
    is_active bool DEFAULT 1,
    created_date datetime NOT NULL,
    created_by varchar(50) NOT NULL,
    updated_date datetime DEFAULT NULL,
    updated_by varchar(50) DEFAULT NULL,
    PRIMARY KEY(record_id)
) /*! CHARACTER SET utf8 COLLATE utf8_bin */;
CREATE INDEX user_roles_idx ON user_roles(username, role_name);


DROP TABLE IF EXISTS roles_permissions;
CREATE TABLE roles_permissions (
    record_id int(11) unsigned NOT NULL AUTO_INCREMENT,
    role_name varchar(128) NULL,
    permission varchar(128) NULL,
    is_active bool DEFAULT 1,
    created_date datetime NOT NULL,
    created_by varchar(50) NOT NULL,
    updated_date datetime DEFAULT NULL,
    updated_by varchar(50) DEFAULT NULL,
    PRIMARY KEY(record_id)
) /*! CHARACTER SET utf8 COLLATE utf8_bin */;
CREATE INDEX roles_permissions_idx ON roles_permissions(role_name, permission);
```
# EhCache Configuration Changes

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

# [API Changes](https://github.com/killbill/killbill-api/compare/215dfdf7a7804600823231c3f51dad41156cff97...HEAD)

TODO: Materialize Summary

# [Plugin API Changes](https://github.com/killbill/killbill-plugin-api/compare/246f1c9c08a91bfa1e1b6584e0a1e1fae0b5f4da...HEAD)

TODO: Materialize Summary

# Plugin config changes

No need to specify a `:database` section in plugin yaml configuration files, sane defaults will be set. Make sure to delete your current configuration to leverage performance tweaks.

# JAX-RS API changes

* `OverdueStateJson#daysBetweenPaymentRetries` is now an array instead of String