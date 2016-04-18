# Summary

# Database Changes

Account name and email are not required anymore (https://github.com/killbill/killbill/issues/270):

```
alter table accounts modify column email varchar(128) default null;
alter table accounts modify column name varchar(100) default null;
alter table accounts modify column first_name_length int default null;

alter table account_history modify column email varchar(128) default null;
alter table account_history modify column name varchar(100) default null;
alter table account_history modify column first_name_length int default null;
```

Account timezone cannot be null anymore (https://github.com/killbill/killbill/pull/402):

```
alter table accounts modify column time_zone varchar(50) not null;
alter table account_history modify column time_zone varchar(50) not null;
```

The DDL has been updated to be compatible with PostgreSQL. While the queries and code are backward compatible, here are the changes:

```
alter table accounts modify record_id serial unique;
alter table accounts modify id varchar(36) not null;
alter table accounts modify currency varchar(3) default null;
alter table accounts modify payment_method_id varchar(36) default null;
alter table accounts modify migrated boolean default false;
alter table accounts modify tenant_record_id bigint unsigned not null default 0;

alter table account_history modify record_id serial unique;
alter table account_history modify id varchar(36) not null;
alter table account_history modify target_record_id bigint unsigned not null;
alter table account_history modify currency varchar(3) default null;
alter table account_history modify payment_method_id varchar(36) default null;
alter table account_history modify migrated boolean default false;
alter table account_history modify change_type varchar(6) not null;
alter table account_history modify tenant_record_id bigint unsigned not null default 0;

alter table account_emails modify record_id serial unique;
alter table account_emails modify id varchar(36) not null;
alter table account_emails modify account_id varchar(36) not null;
alter table account_emails modify is_active boolean default true;
alter table account_emails modify account_record_id bigint unsigned not null;
alter table account_emails modify tenant_record_id bigint unsigned not null default 0;

alter table account_email_history modify record_id serial unique;
alter table account_email_history modify id varchar(36) not null;
alter table account_email_history modify target_record_id bigint unsigned not null;
alter table account_email_history modify account_id varchar(36) not null;
alter table account_email_history modify is_active boolean default true;
alter table account_email_history modify change_type varchar(6) not null;
alter table account_email_history modify account_record_id bigint unsigned not null;
alter table account_email_history modify tenant_record_id bigint unsigned not null default 0;

alter table bus_ext_events modify record_id serial unique;
alter table bus_ext_events modify user_token varchar(36);
alter table bus_ext_events modify creating_owner varchar(50) not null;
alter table bus_ext_events modify processing_owner varchar(50) default null;
alter table bus_ext_events modify error_count int unsigned default 0;
alter table bus_ext_events modify search_key1 bigint unsigned default null;
alter table bus_ext_events modify search_key2 bigint unsigned not null default 0;

alter table bus_ext_events_history modify record_id serial unique;
alter table bus_ext_events_history modify user_token varchar(36);
alter table bus_ext_events_history modify creating_owner varchar(50) not null;
alter table bus_ext_events_history modify processing_owner varchar(50) default null;
alter table bus_ext_events_history modify error_count int unsigned default 0;
alter table bus_ext_events_history modify search_key1 bigint unsigned default null;
alter table bus_ext_events_history modify search_key2 bigint unsigned not null default 0;

alter table catalog_override_plan_definition modify record_id serial unique;
alter table catalog_override_plan_definition modify is_active boolean default true;
alter table catalog_override_plan_definition modify tenant_record_id bigint unsigned not null default 0;

alter table catalog_override_phase_definition modify record_id serial unique;
alter table catalog_override_phase_definition modify currency varchar(3) not null;
alter table catalog_override_phase_definition modify tenant_record_id bigint unsigned not null default 0;

alter table catalog_override_plan_phase modify record_id serial unique;
alter table catalog_override_plan_phase modify phase_number smallint unsigned not null;
alter table catalog_override_plan_phase modify phase_def_record_id bigint unsigned not null;
alter table catalog_override_plan_phase modify target_plan_def_record_id bigint unsigned not null;
alter table catalog_override_plan_phase modify tenant_record_id bigint unsigned not null default 0;

alter table subscription_events modify record_id serial unique;
alter table subscription_events modify id varchar(36) not null;
alter table subscription_events modify subscription_id varchar(36) not null;
alter table subscription_events modify current_version int default 1;
alter table subscription_events modify is_active boolean default true;
alter table subscription_events modify account_record_id bigint unsigned not null;
alter table subscription_events modify tenant_record_id bigint unsigned not null default 0;

alter table subscriptions modify record_id serial unique;
alter table subscriptions modify id varchar(36) not null;
alter table subscriptions modify bundle_id varchar(36) not null;
alter table subscriptions modify active_version int default 1;
alter table subscriptions modify account_record_id bigint unsigned not null;
alter table subscriptions modify tenant_record_id bigint unsigned not null default 0;

alter table bundles modify record_id serial unique;
alter table bundles modify id varchar(36) not null;
alter table bundles modify account_id varchar(36) not null;
alter table bundles modify account_record_id bigint unsigned not null;
alter table bundles modify tenant_record_id bigint unsigned not null default 0;

alter table blocking_states modify record_id serial unique;
alter table blocking_states modify id varchar(36) not null;
alter table blocking_states modify blockable_id varchar(36) not null;
alter table blocking_states modify is_active boolean default true;
alter table blocking_states modify account_record_id bigint unsigned not null;
alter table blocking_states modify tenant_record_id bigint unsigned not null default 0;

alter table invoice_items modify record_id serial unique;
alter table invoice_items modify id varchar(36) not null;
alter table invoice_items modify invoice_id varchar(36) not null;
alter table invoice_items modify account_id varchar(36) not null;
alter table invoice_items modify bundle_id varchar(36);
alter table invoice_items modify subscription_id varchar(36);
alter table invoice_items modify currency varchar(3) not null;
alter table invoice_items modify linked_item_id varchar(36);
alter table invoice_items modify account_record_id bigint unsigned not null;
alter table invoice_items modify tenant_record_id bigint unsigned not null default 0;

alter table invoices modify record_id serial unique;
alter table invoices modify id varchar(36) not null;
alter table invoices modify account_id varchar(36) not null;
alter table invoices modify currency varchar(3) not null;
alter table invoices modify account_record_id bigint unsigned not null;
alter table invoices modify tenant_record_id bigint unsigned not null default 0;

alter table invoice_payments modify record_id serial unique;
alter table invoice_payments modify id varchar(36) not null;
alter table invoice_payments modify invoice_id varchar(36) not null;
alter table invoice_payments modify payment_id varchar(36);
alter table invoice_payments modify currency varchar(3) not null;
alter table invoice_payments modify processed_currency varchar(3) not null;
alter table invoice_payments modify linked_invoice_payment_id varchar(36) default null;
alter table invoice_payments modify account_record_id bigint unsigned not null;
alter table invoice_payments modify tenant_record_id bigint unsigned not null default 0;

alter table payment_attempts modify record_id serial unique;
alter table payment_attempts modify id varchar(36) not null;
alter table payment_attempts modify account_id varchar(36) not null;
alter table payment_attempts modify payment_method_id varchar(36) default null;
alter table payment_attempts modify payment_external_key varchar(128) not null;
alter table payment_attempts modify transaction_id varchar(36);
alter table payment_attempts modify transaction_external_key varchar(128) not null;
alter table payment_attempts modify currency varchar(3);
alter table payment_attempts modify plugin_properties mediumblob;
alter table payment_attempts modify account_record_id bigint unsigned not null;
alter table payment_attempts modify tenant_record_id bigint unsigned not null default 0;

alter table payment_attempt_history modify record_id serial unique;
alter table payment_attempt_history modify id varchar(36) not null;
alter table payment_attempt_history modify target_record_id bigint unsigned not null;
alter table payment_attempt_history modify account_id varchar(36) not null;
alter table payment_attempt_history modify payment_method_id varchar(36) default null;
alter table payment_attempt_history modify payment_external_key varchar(128) not null;
alter table payment_attempt_history modify transaction_id varchar(36);
alter table payment_attempt_history modify transaction_external_key varchar(128) not null;
alter table payment_attempt_history modify currency varchar(3);
alter table payment_attempt_history modify plugin_properties mediumblob;
alter table payment_attempt_history modify change_type varchar(6) not null;
alter table payment_attempt_history modify account_record_id bigint unsigned not null;
alter table payment_attempt_history modify tenant_record_id bigint unsigned not null default 0;

alter table payment_methods modify record_id serial unique;
alter table payment_methods modify id varchar(36) not null;
alter table payment_methods modify account_id varchar(36) not null;
alter table payment_methods modify is_active boolean default true;
alter table payment_methods modify account_record_id bigint unsigned not null;
alter table payment_methods modify tenant_record_id bigint unsigned not null default 0;

alter table payment_method_history modify record_id serial unique;
alter table payment_method_history modify id varchar(36) not null;
alter table payment_method_history modify target_record_id bigint unsigned not null;
alter table payment_method_history modify account_id varchar(36) not null;
alter table payment_method_history modify is_active boolean default true;
alter table payment_method_history modify change_type varchar(6) not null;
alter table payment_method_history modify account_record_id bigint unsigned not null;
alter table payment_method_history modify tenant_record_id bigint unsigned not null default 0;

alter table payments modify record_id serial unique;
alter table payments modify id varchar(36) not null;
alter table payments modify account_id varchar(36) not null;
alter table payments modify payment_method_id varchar(36) not null;
alter table payments modify account_record_id bigint unsigned not null;
alter table payments modify tenant_record_id bigint unsigned not null default 0;

alter table payment_history modify record_id serial unique;
alter table payment_history modify id varchar(36) not null;
alter table payment_history modify target_record_id bigint unsigned not null;
alter table payment_history modify account_id varchar(36) not null;
alter table payment_history modify payment_method_id varchar(36) not null;
alter table payment_history modify change_type varchar(6) not null;
alter table payment_history modify account_record_id bigint unsigned not null;
alter table payment_history modify tenant_record_id bigint unsigned not null default 0;

alter table payment_transactions modify record_id serial unique;
alter table payment_transactions modify id varchar(36) not null;
alter table payment_transactions modify attempt_id varchar(36) default null;
alter table payment_transactions modify currency varchar(3);
alter table payment_transactions modify processed_currency varchar(3);
alter table payment_transactions modify payment_id varchar(36) not null;
alter table payment_transactions modify account_record_id bigint unsigned not null;
alter table payment_transactions modify tenant_record_id bigint unsigned not null default 0;

alter table payment_transaction_history modify record_id serial unique;
alter table payment_transaction_history modify id varchar(36) not null;
alter table payment_transaction_history modify attempt_id varchar(36) default null;
alter table payment_transaction_history modify target_record_id bigint unsigned not null;
alter table payment_transaction_history modify currency varchar(3);
alter table payment_transaction_history modify processed_currency varchar(3);
alter table payment_transaction_history modify payment_id varchar(36) not null;
alter table payment_transaction_history modify change_type varchar(6) not null;
alter table payment_transaction_history modify account_record_id bigint unsigned not null;
alter table payment_transaction_history modify tenant_record_id bigint unsigned not null default 0;

alter table _invoice_payment_control_plugin_auto_pay_off modify record_id serial unique;
alter table _invoice_payment_control_plugin_auto_pay_off modify attempt_id varchar(36) not null;
alter table _invoice_payment_control_plugin_auto_pay_off modify account_id varchar(36) not null;
alter table _invoice_payment_control_plugin_auto_pay_off modify payment_id varchar(36);
alter table _invoice_payment_control_plugin_auto_pay_off modify payment_method_id varchar(36) not null;
alter table _invoice_payment_control_plugin_auto_pay_off modify currency varchar(3);
alter table _invoice_payment_control_plugin_auto_pay_off modify is_active boolean default true;

alter table rolled_up_usage modify record_id serial unique;
alter table rolled_up_usage modify id varchar(36) not null;
alter table rolled_up_usage modify subscription_id varchar(36);
alter table rolled_up_usage modify account_record_id bigint unsigned not null;
alter table rolled_up_usage modify tenant_record_id bigint unsigned not null default 0;

alter table custom_fields modify record_id serial unique;
alter table custom_fields modify id varchar(36) not null;
alter table custom_fields modify object_id varchar(36) not null;
alter table custom_fields modify is_active boolean default true;
alter table custom_fields modify account_record_id bigint unsigned not null;
alter table custom_fields modify tenant_record_id bigint unsigned not null default 0;

alter table custom_field_history modify record_id serial unique;
alter table custom_field_history modify id varchar(36) not null;
alter table custom_field_history modify target_record_id bigint unsigned not null;
alter table custom_field_history modify object_id varchar(36) not null;
alter table custom_field_history modify is_active boolean default true;
alter table custom_field_history modify change_type varchar(6) not null;
alter table custom_field_history modify account_record_id bigint unsigned not null;
alter table custom_field_history modify tenant_record_id bigint unsigned not null default 0;

alter table tag_definitions modify record_id serial unique;
alter table tag_definitions modify id varchar(36) not null;
alter table tag_definitions modify is_active boolean default true;
alter table tag_definitions modify tenant_record_id bigint unsigned not null default 0;

alter table tag_definition_history modify record_id serial unique;
alter table tag_definition_history modify id varchar(36) not null;
alter table tag_definition_history modify target_record_id bigint unsigned not null;
alter table tag_definition_history modify is_active boolean default true;
alter table tag_definition_history modify change_type varchar(6) not null;
alter table tag_definition_history modify account_record_id bigint unsigned default null;
alter table tag_definition_history modify tenant_record_id bigint unsigned not null default 0;

alter table tags modify record_id serial unique;
alter table tags modify id varchar(36) not null;
alter table tags modify tag_definition_id varchar(36) not null;
alter table tags modify object_id varchar(36) not null;
alter table tags modify is_active boolean default true;
alter table tags modify account_record_id bigint unsigned not null;
alter table tags modify tenant_record_id bigint unsigned not null default 0;

alter table tag_history modify record_id serial unique;
alter table tag_history modify id varchar(36) not null;
alter table tag_history modify target_record_id bigint unsigned not null;
alter table tag_history modify object_id varchar(36) not null;
alter table tag_history modify tag_definition_id varchar(36) not null;
alter table tag_history modify is_active boolean default true;
alter table tag_history modify change_type varchar(6) not null;
alter table tag_history modify account_record_id bigint unsigned not null;
alter table tag_history modify tenant_record_id bigint unsigned not null default 0;

alter table audit_log modify record_id serial unique;
alter table audit_log modify id varchar(36) not null;
alter table audit_log modify target_record_id bigint unsigned not null;
alter table audit_log modify change_type varchar(6) not null;
alter table audit_log modify user_token varchar(36);
alter table audit_log modify account_record_id bigint unsigned default null;
alter table audit_log modify tenant_record_id bigint unsigned not null default 0;

alter table notifications modify record_id serial unique;
alter table notifications modify user_token varchar(36);
alter table notifications modify creating_owner varchar(50) not null;
alter table notifications modify processing_owner varchar(50) default null;
alter table notifications modify error_count int unsigned default 0;
alter table notifications modify search_key1 bigint unsigned not null;
alter table notifications modify search_key2 bigint unsigned not null default 0;
alter table notifications modify queue_name varchar(64) not null;
alter table notifications modify future_user_token varchar(36);

alter table notifications_history modify record_id serial unique;
alter table notifications_history modify user_token varchar(36);
alter table notifications_history modify creating_owner varchar(50) not null;
alter table notifications_history modify processing_owner varchar(50) default null;
alter table notifications_history modify error_count int unsigned default 0;
alter table notifications_history modify search_key1 bigint unsigned not null;
alter table notifications_history modify search_key2 bigint unsigned not null default 0;
alter table notifications_history modify queue_name varchar(64) not null;
alter table notifications_history modify future_user_token varchar(36);

alter table bus_events modify record_id serial unique;
alter table bus_events modify user_token varchar(36);
alter table bus_events modify creating_owner varchar(50) not null;
alter table bus_events modify processing_owner varchar(50) default null;
alter table bus_events modify error_count int unsigned default 0;
alter table bus_events modify search_key1 bigint unsigned default null;
alter table bus_events modify search_key2 bigint unsigned not null default 0;

alter table bus_events_history modify record_id serial unique;
alter table bus_events_history modify user_token varchar(36);
alter table bus_events_history modify creating_owner varchar(50) not null;
alter table bus_events_history modify processing_owner varchar(50) default null;
alter table bus_events_history modify error_count int unsigned default 0;
alter table bus_events_history modify search_key1 bigint unsigned default null;
alter table bus_events_history modify search_key2 bigint unsigned not null default 0;

alter table sessions modify record_id serial unique;
alter table sessions modify timeout int;

alter table users modify record_id serial unique;
alter table users modify is_active boolean default true;

alter table user_roles modify record_id serial unique;
alter table user_roles modify is_active boolean default true;

alter table roles_permissions modify record_id serial unique;
alter table roles_permissions modify is_active boolean default true;

alter table tenants modify record_id serial unique;
alter table tenants modify id varchar(36) not null;

alter table tenant_kvs modify record_id serial unique;
alter table tenant_kvs modify id varchar(36) not null;
alter table tenant_kvs modify tenant_record_id bigint unsigned not null default 0;
alter table tenant_kvs modify is_active boolean default true;

alter table tenant_broadcasts modify record_id serial unique;
alter table tenant_broadcasts modify id varchar(36) not null;
alter table tenant_broadcasts modify target_record_id bigint unsigned default null;
alter table tenant_broadcasts modify tenant_record_id bigint unsigned not null default 0;
alter table tenant_broadcasts modify user_token varchar(36);
```

The invoice_payment table has a new column `success`:

```
alter table invoice_payments add column success tinyint(1) default 1 after linked_invoice_payment_id;
```

The invoice_items table has a new index:

```
create index invoice_items_linked_item_id on invoice_items(linked_item_id asc);
```

New tables `node_infos` and `service_broadcasts`:

```
DROP TABLE IF EXISTS node_infos;
CREATE TABLE node_infos (
    record_id serial unique,
    node_name varchar(50) NOT NULL,
    boot_date datetime NOT NULL,
    updated_date datetime DEFAULT NULL,
    node_info text NOT NULL,
    is_active boolean default true,
    PRIMARY KEY(record_id)
) /*! CHARACTER SET utf8 COLLATE utf8_bin */;
CREATE UNIQUE INDEX node_name_idx ON node_infos(node_name);


DROP TABLE IF EXISTS service_broadcasts;
CREATE TABLE service_broadcasts (
    record_id serial unique,
    service_name varchar(50) NOT NULL,
    type varchar(64) NOT NULL,
    event text NOT NULL,
    created_date datetime NOT NULL,
    created_by varchar(50) NOT NULL,
    PRIMARY KEY(record_id)
) /*! CHARACTER SET utf8 COLLATE utf8_bin */;
```

# Configuration Changes

* `org.killbill.server.multitenant.hash_iterations` has been renamed to `org.killbill.security.shiroNbHashIterations`

## Configuration for Bus and NotificationQ 

The code for the bus and notificationQ have changed and we now export 3 modes (STICKY_POLLING, SITCKY_EVENTS, POLLING). In addition there is now one thread retrieving the 'ready entries' and a pool of thread that is used to dispatch the events across the handlers. As a result the configuration for the bus has changed:
* Default values for notification and bus events [have changed](https://github.com/killbill/killbill-commons/commit/e0ec0ca2c301bb3ea917e8f0328164c1b8f2a27e).
* [Simplification for the configuration](https://github.com/killbill/killbill-commons/commit/0cb7b0e6ca84a5f9c1f11f6a8f58c76cacc8d916)   

## EhCache

* Added new ehcache entries `account-immutable`, `account-bcd` and `tenant`

# Data Format

The JSON for all the payment bus events [has changed](https://github.com/killbill/killbill/commit/ec0877ba12e75fd44719c2517204a021f179641c). The following new fields are now available on all 3 events (`PaymentInfoEvent`, `PaymentPluginErrorEvent`, `PaymentErrorEvent`):
* `amount`
* `currency`
* `status`
* `paymentTransactionId`
* `transactionType`
* `effectiveDate `

# API Changes

## Plugin API Changes

* Renaming of the `routing` plugin api to `control` plugin apis
* `InvoicePluginApi#getAdditionalInvoiceItems` now has `boolean dryRun` as a second parameter

## JAXRS Changes

* Added ability to return gzip responses when passing the `Accept-Encoding: gzip` header
* Changed the invoiceDryRun endpoint
