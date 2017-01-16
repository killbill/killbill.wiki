# Common Issues

## Invoices

### Invoices not generated

* The bus might be mis-configured. See [Kill Bill Bus and Notification Queue Configuration](https://github.com/killbill/killbill/wiki/Kill-Bill-Bus-and-Notification-Queue-Configuration).
* There is nothing to be generated. You can verify this by triggering an invoice generation manually through [POST /1.0/kb/invoices](http://killbill.io/api/#!/1.0kbinvoices/createFutureInvoice).

### Incorrect invoice items generated

* Verify your catalog configuration, as it drives the subscription Bill Cycle Day (BCD) and eventually invoicing.
* If you think it's a bug, please reach out to the [mailing-list](https://groups.google.com/forum/#!forum/killbilling-users).


# Exporting Account Data

Kill Bill has an endpoint that allows you to export all of the data associated to a given (problematic) customer `Account`. 


Assuming your typical tenant `bob/lazar` and an `Account` whose `id` is `9a1870ea-daca-4c3f-b5af-22237fcd4ae6`, you would need to run the following command:

```
curl -v \
-u admin:password \
-H "X-Killbill-ApiKey: bob" \
-H "X-Killbill-ApiSecret: lazar" \
-H "X-Killbill-CreatedBy: demo" \
-H "Content-Type: text/plain" \
"http://127.0.0.1:8080/1.0/kb/export/9a1870ea-daca-4c3f-b5af-22237fcd4ae6" > /tmp/account_9a1870ea-daca-4c3f-b5af-22237fcd4ae6.data
```

The file `/tmp/account_9a1870ea-daca-4c3f-b5af-22237fcd4ae6.data` is a dump for that Account data and can be loaded into your database using the script [import-account](https://github.com/killbill/killbill/blob/master/bin/import-account)