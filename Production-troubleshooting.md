# Common Issues

## Invoices

### Invoices not generated

* The bus might be mis-configured. See [Kill Bill Bus and Notification Queue Configuration](https://github.com/killbill/killbill/wiki/Kill-Bill-Bus-and-Notification-Queue-Configuration).
* There is nothing to be generated. You can verify this by triggering an invoice generation manually through [POST /1.0/kb/invoices](http://killbill.io/api/#!/1.0kbinvoices/createFutureInvoice).

### Incorrect invoice items generated

* Verify your catalog configuration, as it drives the subscription Bill Cycle Day (BCD) and eventually invoicing.
* If you think it's a bug, please reach out to the [mailing-list](https://groups.google.com/forum/#!forum/killbilling-users).

# Debugging issues

Make sure you have [KPM](https://github.com/killbill/killbill-cloud/tree/master/kpm) 0.5.0 (or later).

## Exporting Account data

```
kpm account --export=ACCOUNT_ID --killbill-api-credentials=Ivan Getting --killbill-credentials=admin password --killbill-url=http://127.0.0.1:8080
```

## Exporting System information

```
kpm system
```