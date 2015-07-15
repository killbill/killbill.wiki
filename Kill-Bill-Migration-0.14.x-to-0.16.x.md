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

## JAXRS Changes
