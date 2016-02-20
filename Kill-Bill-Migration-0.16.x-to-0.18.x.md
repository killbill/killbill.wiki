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

## Plugin API Changes

## JAXRS Changes