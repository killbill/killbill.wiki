# Configuration Changes

* Ehcache

Added new Ehcache entries `tenant-config` and `tenant-payment-state-machine-config`:

```

<cache name="tenant-config"
       maxElementsInMemory="1000"
       maxElementsOnDisk="0"
       overflowToDisk="false"
       diskPersistent="false"
       memoryStoreEvictionPolicy="LFU"
       statistics="true">
    <cacheEventListenerFactory
            class="org.killbill.billing.util.cache.ExpirationListenerFactory"
            properties=""/>
</cache>

<cache name="tenant-payment-state-machine-config"
       maxElementsInMemory="100"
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

* Overdue

The **controlTag** element was renamed and a new concept is implemented. OverdueCondition configuration contains now two ways to validate account tags for Overdue.
 
1. **controlTagInclusion**: allow Overdue state if one of the account's tags match with this value.
2. **controlTagExclusion**: exclude Overdue state if one of the account's tags match with this value.

```XML
<condition>
    ...
    <controlTagInclusion>MANUAL_PAY</controlTagInclusion>
</condition>

<condition>
    ...
    <controlTagExclusion>MANUAL_PAY</controlTagExclusion>
</condition>
```

# API Changes

Semantics change around dates:

1. `DateTime` are not supported at the API level. Instead one must specify a `LocalDate` to be interpreted by the system in the account timezone
2. Passing null dates means the operation should occur right now; if not, the date provided is used (and action will happen in the 24 hours window associated with that date, or immediately if this is set in the past)

## Java API Changes

* Catalog APIs:
  * Enhanced `Plan` api to also return the `Pricelist` on which it was configured
* Invoice APIs:
  * Ability to set description when entering credit
* Overdue APIs:
  * Ability to retrieve the account `OverdueState`
* Migration APIs [See migration doc](http://docs.killbill.io/0.16/migration_guide.html):
  * Removed unused subscription migration api 
* Subscription APIs:
  * Enhanced subscription create apis to be able to specify both an `entitlementEffectiveDate` and a `billingEffectiveDate`
  * Added new `EntitlementState.PENDING`
* Low level `BlockingState` apis (See blog about [BlockingState](http://killbill.io/blog/blockingstate-abstractions/)):
  * Ability to add `BlockingState` entries
  * Ability to query `BlockingState` entries

## Plugin API Changes

* Modified entitlement plugin apis to add missing operations:
  * `ADD_BLOCKING_STATE`
  * `PAUSE_BUNDLE` (previously PAUSE_SUBSCRIPTION)
  * `RESUME_BUNDLE` (previously RESUME_SUBSCRIPTION)
  * `UPDATE_BUNDLE_EXTERNAL_KEY`
  * `UNCANCEL_SUBSCRIPTION`

## (External) BUS events

* Added new events:
  * `INVOICE_PAYMENT` : Sent when an payment occurred against an invoice
  * `ADD_BLOCKING_STATE` (along with json `BlockingStateMetadata`) :  Sent on the effective date of the event (does not include entitlement `BlockingState` events which are sent as separate events
  * `ENTITLEMENT_CREATION` : Sent when the entitlement associated to a subscription starts
  * `ENTITLEMENT_CANCEL` : Sent when the entitlement associated to a subscription stops


## JAXRS Changes

* New `description` field for model `CreditJson`
* New query parameters `entitlementDate` and `billingDate` when creating subscription in `SubscriptionResource`(and deprecate `requestedDate`)
* Added new query parameter `paymentControlPluginNames` in `PaymentResource`. It was missing on some apis (symmetry with other payment apis)
* Added new apis to set and retrieve `BlockingState`
* Swagger APIs are now at `/swagger.json`

# Plugins

We [renamed the wrong package name](https://github.com/killbill/killbill/issues/167) `org.killbill.killbill.osgi` to `org.killbill.billing.osgi` which probably means java plugins need to be recompiled:

* Import statement from java code should be changed
* The `Import-Package` section for the `maven-bundle-plugin` may need to be modified to import these new packages. Example in [analytics plugin](https://github.com/killbill/killbill-analytics-plugin/blob/work-for-release-0.17.0/pom.xml#L252)

# Database changes

Started from `0.16.3`, we now provide migration scripts to migrate from one version to the next. See [database migration doc](http://docs.killbill.io/0.16/database_migrations.html) for more details.

For reference, the full migration SQL is:

```
CREATE TABLE `schema_version` (
  `installed_rank` int(11) NOT NULL,
  `version` varchar(50) DEFAULT NULL,
  `description` varchar(200) NOT NULL,
  `type` varchar(20) NOT NULL,
  `script` varchar(1000) NOT NULL,
  `checksum` int(11) DEFAULT NULL,
  `installed_by` varchar(100) NOT NULL,
  `installed_on` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `execution_time` int(11) NOT NULL,
  `success` tinyint(1) NOT NULL,
  PRIMARY KEY (`installed_rank`),
  KEY `schema_version_s_idx` (`success`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
;

insert into schema_version (installed_rank, version, description, type, script, installed_by, installed_on, execution_time, success) VALUES (1, 1, '<< Flyway Baseline >>', 'BASELINE', '<< Flyway Baseline >>', 'admin', NOW(), 0, 1);

BEGIN;
drop index payment_methods_active_accnt on payment_methods;
INSERT INTO schema_version (`installed_rank`,`version`,`description`,`type`,`script`,`checksum`,`installed_by`,`execution_time`,`success`) VALUES (3,'20160324060345','revisit payment methods indexes 509','SQL','V20160324060345__revisit_payment_methods_indexes_509.sql',-1397525869,SUBSTRING_INDEX(USER(),'@',1),-1,true);
alter table custom_fields modify field_name varchar(64) NOT NULL;
alter table custom_field_history modify field_name varchar(64);
INSERT INTO schema_version (`installed_rank`,`version`,`description`,`type`,`script`,`checksum`,`installed_by`,`execution_time`,`success`) VALUES (4,'20160517224709','increase field name length','SQL','V20160517224709__increase_field_name_length.sql',1218796690,SUBSTRING_INDEX(USER(),'@',1),-1,true);
alter table subscriptions drop column active_version;
alter table subscriptions add column migrated bool NOT NULL default FALSE after charged_through_date;
alter table subscription_events drop column requested_date;
alter table subscription_events drop column current_version;
INSERT INTO schema_version (`installed_rank`,`version`,`description`,`type`,`script`,`checksum`,`installed_by`,`execution_time`,`success`) VALUES (5,'20160915180903','cleanup 499','SQL','V20160915180903__cleanup_499.sql',1523191779,SUBSTRING_INDEX(USER(),'@',1),-1,true);
alter table subscription_events change event_type event_type varchar(15) NOT NULL;
alter table subscription_events add column billing_cycle_day_local int DEFAULT NULL after price_list_name;
INSERT INTO schema_version (`installed_rank`,`version`,`description`,`type`,`script`,`checksum`,`installed_by`,`execution_time`,`success`) VALUES (6,'20160915180904','bcd 546','SQL','V20160915180904__bcd_546.sql',-1780773441,SUBSTRING_INDEX(USER(),'@',1),-1,true);
alter table rolled_up_usage add column tracking_id varchar(128) NOT NULL after amount;
alter table rolled_up_usage change subscription_id subscription_id varchar(36) not null;
alter table rolled_up_usage change unit_type unit_type varchar(255) not null;
INSERT INTO schema_version (`installed_rank`,`version`,`description`,`type`,`script`,`checksum`,`installed_by`,`execution_time`,`success`) VALUES (7,'20160915180905','tracking id 502','SQL','V20160915180905__tracking_id_502.sql',-875563955,SUBSTRING_INDEX(USER(),'@',1),-1,true);
CREATE TABLE invoice_parent_children (
    record_id serial unique,
    id varchar(36) NOT NULL,
    parent_invoice_id varchar(36) NOT NULL,
    child_invoice_id varchar(36) NOT NULL,
    child_account_id varchar(36) NOT NULL,
    created_by varchar(50) NOT NULL,
    created_date datetime NOT NULL,
    account_record_id bigint /*! unsigned */ not null,
    tenant_record_id bigint /*! unsigned */ not null default 0,
    PRIMARY KEY(record_id)
) /*! CHARACTER SET utf8 COLLATE utf8_bin */;
CREATE UNIQUE INDEX invoice_parent_children_id ON invoice_parent_children(id);
CREATE INDEX invoice_parent_children_invoice_id ON invoice_parent_children(parent_invoice_id);
CREATE INDEX invoice_parent_children_tenant_account_record_id ON invoice_parent_children(tenant_record_id, account_record_id);
alter table invoice_items add column child_account_id varchar(36) after account_id;
alter table invoice_items modify start_date date;
alter table invoices add column  parent_invoice bool NOT NULL DEFAULT FALSE after migrated;
alter table invoices modify target_date date;
drop index invoices_account_target on invoices;
create index invoices_account on invoices(account_id asc);
INSERT INTO schema_version (`installed_rank`,`version`,`description`,`type`,`script`,`checksum`,`installed_by`,`execution_time`,`success`) VALUES (8,'20163502123517','invoice ha 459','SQL','V20163502123517__invoice_ha_459.sql',-714151617,SUBSTRING_INDEX(USER(),'@',1),-1,true);
alter table accounts add column parent_account_id varchar(36) DEFAULT NULL after billing_cycle_day_local;
alter table accounts add column is_payment_delegated_to_parent boolean DEFAULT FALSE after parent_account_id;
alter table account_history add column parent_account_id varchar(36) DEFAULT NULL after billing_cycle_day_local;
alter table account_history add column is_payment_delegated_to_parent boolean DEFAULT FALSE after parent_account_id;
INSERT INTO schema_version (`installed_rank`,`version`,`description`,`type`,`script`,`checksum`,`installed_by`,`execution_time`,`success`) VALUES (9,'20163917173936','parent account 456','SQL','V20163917173936__parent_account_456.sql',105762040,SUBSTRING_INDEX(USER(),'@',1),-1,true);
alter table invoices add column status varchar(15) NOT NULL after currency;
update invoices set status = 'COMMITTED';
INSERT INTO schema_version (`installed_rank`,`version`,`description`,`type`,`script`,`checksum`,`installed_by`,`execution_time`,`success`) VALUES (10,'20163917173937','invoice status 459','SQL','V20163917173937__invoice_status_459.sql',250252045,SUBSTRING_INDEX(USER(),'@',1),-1,true);
COMMIT;
```

