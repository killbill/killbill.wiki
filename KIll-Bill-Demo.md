# Overview

## Purpose

We have created a simple demo that can be accessible from the [our main web site](http://demo.killbill.io/). The purpose is to demonstrate the power and flexibility of our admin UI (also referred to as [KAUI](https://github.com/killbill/killbill-admin-ui), Kill Bill Admin UI), and also showcase through some well constructed accounts some specific functionalities of the system.

## Setup

The demo runs on AWS and is composed of the following components:
* An instance of Kill Bill server runs on one EC2 instance
* An instance of KAUI runs on one EC2 instance
* An instance of RDS (mysql) serves the databases for Kill Bill server and KAUI and also runs on its own EC2 instance


The system has been configured with multiple tenants, but for the purpose of that demo, we only care about the *demo* tenant. The system has also been configured with different credentials (having access to some or all tenants), and having each a set of specific [permissions](https://github.com/killbill/killbill-api/blob/master/src/main/java/org/killbill/billing/security/Permission.java)

We only share with the rest of the world a read-only set of credential for the *demo* tenant, which means that any actions changing the state of that system will trigger a `401 Unauthorized` response from the server. Note that KAUI also understands permissions and usually hides the links for which a given user cannot access, but we thought it would be more interesting to show the existing actions, even though the user does not have the correct rights:

```
username: demo_ro
password: demo_ro
```

When login with those credentials, KAUI will immediately select the *demo* tenant, one will be able to play around using the synthetic data we generated for the purpose of that demo.

## Catalog and Synthetic Data

The data has been generated using some [scripts](https://github.com/killbill/killbill-integration-tests/tree/master/killbill-integration-tests/seed) and is based on a [cloud catalog](https://github.com/killbill/killbill-integration-tests/blob/master/killbill-integration-tests/resources/SeedCloudCatalog.xml). The idea behind the *Cloud* catalog is to simulate a SAAS service similar to AWS, where customers can pay for servers. 

The users have the choices to either be billed purely based on their usage, or to reserve instances (recurring subscriptions) and then be billed for their usage at a lower price. The usage billing happen in arrear at the end of each month, and the recurring subscriptions for the reserved instance happens in advance at the beginning of the period. The following plans are available from this catalog:
* `on-demand-metal-no-bp`: raw hardware with no subscription (pure usage model)
* `reserved-metal-annual-bp`: raw hardware, with a yearly reservation
* `reserved-metal-monthly-bp`: raw hardware, with a monthly reservation
* `reserved-vm-monthly-bp`: VM, with a monthly reservation
* `reserved-metal-monthly-trial-bp`: raw hardware, with a monthly reservation and a 14 days free trial period
* `reserved-vm-monthly-trial-bp`: VM, with a monthly reservation and a 14 days free trial period

In addition the catalog also adds an ADD_ON product that is included by default with all the '*-metal-*' plans and can be purchase in addition for the '*-vm-*' plans.

Finally, in order to keep things simple, we are only billing based on unit `cpu-hour`.

The catalog is available across 5 different currencies (USD, GBP, EUR, JPY, BTC (considered a currency)).

