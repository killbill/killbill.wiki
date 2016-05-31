## Database changes

The accounts table has two new columns: `parent_account_id` and `is_payment_delegated_to_parent`:

```
alter table accounts add column parent_account_id varchar(36) DEFAULT NULL after billing_cycle_day_local;
alter table accounts add column is_payment_delegated_to_parent boolean DEFAULT FALSE after parent_account_id;

alter table account_history add column parent_account_id varchar(36) DEFAULT NULL after billing_cycle_day_local;
alter table account_history add column is_payment_delegated_to_parent boolean DEFAULT FALSE after parent_account_id;
```

The invoices table has a new column: `status`:

```
alter table invoices add column status varchar(15) NOT NULL after currency;
update invoices set status = 'COMMITTED';
```

The subscriptions table was modified to remove unused `active_version` and has new field `migrated`:
```
alter table subscriptions drop column active_version;
alter table subscriptions add column migrated bool NOT NULL default FALSE after charged_through_date;
```

The subscription_events table was modified to remove unused `requested_date` and `current_version`; it also modified the length of `event_type` and added a new field `billing_cycle_day_local`:

```
alter table subscription_events drop column requested_date;
alter table subscription_events drop column current_version;
alter table subscription_events change event_type event_type varchar(15) NOT NULL;
alter table subscription_events add column billing_cycle_day_local int DEFAULT NULL after price_list_name;
```

The `rolled_up_usage` table was modified to add new column `tracking_id` used for idempotency:

```
alter table rolled_up_usage add column tracking_id varchar(128) NOT NULL after amount;
```

Constraints have been added on the `rolled_up_usage` table:

```
alter table rolled_up_usage change subscription_id subscription_id varchar(36) not null;
alter table rolled_up_usage change unit_type unit_type varchar(255) not null;
```

# Configuration Changes

* EhCache

Added new ehcache entries `tenant-config`.

# API Changes

Semantics change around dates:

1. `DateTime` are not supported at the api level. Instead one must specify a `LocalDate` to be interpreted in the account timezone
2. Passing null dates means the operation should occur right now; if not the date provided is used (and action will happen in the 24 hours window associated with that date, or immediately if this is set in the past)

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


# Plugins

We [renamed the wrong package name](https://github.com/killbill/killbill/issues/167) `org.killbill.killbill.osgi` to `org.killbill.billing.osgi` which probably means java plugins need to be recompiled:

* Import statement from java code should be changed
* The `Import-Package` section for the `maven-bundle-plugin` may need to be modified to import these new packages. Example in [analytics plugin](https://github.com/killbill/killbill-analytics-plugin/blob/work-for-release-0.17.0/pom.xml#L252)


