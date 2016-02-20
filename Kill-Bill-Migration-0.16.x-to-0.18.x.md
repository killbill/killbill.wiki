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

# Configuration Changes

# API Changes

## Java API Changes

* Catalog APIs:
  * Enhanced `Plan` api to also return the `Pricelist` on which it was configured
* Invoice APIs:
  * Ability to set description when entering credit
* Migration APIs [See migration doc](http://docs.killbill.io/0.16/migration_guide.html):
  * Removed unused subscription migration api 
* Subscription APIs:
  * Enhanced subscription create apis to be able to specify both an `entitlementEffectiveDate` and a `billingEffectiveDate`
* Low level `BlockingState` apis (See blog about [BlockingState](http://killbill.io/blog/blockingstate-abstractions/)):
  * Ability to add `BlockingState` entries
  * Ability to query `BlockingState` entries


## Plugin API Changes

## JAXRS Changes

* `CreditResource` have a new `description` field