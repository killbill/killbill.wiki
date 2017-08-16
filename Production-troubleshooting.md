If you think you have found a bug, please reach out to the [mailing-list](https://groups.google.com/forum/#!forum/killbilling-users) first. See also our tips for [reporting bugs](https://github.com/killbill/killbill/blob/master/.github/CONTRIBUTING.md).

# Common Issues

Make sure to go through our [pre and post deployment checklist](http://docs.killbill.io/latest/userguide_deployment.html#_pre_and_post_deployment_checklist) first.

## Invoices

### Invoices not generated

* The bus might be mis-configured. See [Kill Bill Bus and Notification Queue Configuration](https://github.com/killbill/killbill/wiki/Kill-Bill-Bus-and-Notification-Queue-Configuration).
* There is nothing to be generated. You can verify this by triggering an invoice generation manually through [POST /1.0/kb/invoices](http://killbill.io/api/#!/1.0kbinvoices/createFutureInvoice).

### Incorrect invoice items generated

* Verify your catalog configuration, as it drives the subscription Bill Cycle Day (BCD) and eventually invoicing.

# Debugging issues

Make sure you have [KPM](https://github.com/killbill/killbill-cloud/tree/master/kpm) 0.6.0 (or later).

**When reporting issues on the mailing-list, please attach the output of the following command:**

```
kpm diagnostic --killbill-api-credentials=bob lazar \
               --killbill-credentials=admin password \
               --killbill-url=http://127.0.0.1:8080 \
               --bundles-dir=/var/tmp/bundles \
               --killbill-web-path=/var/lib/tomcat7/webapps/ROOT/ \
               --kaui-web-path=/var/lib/tomcat7/webapps/ROOT/ \
               --log-dir=/var/lib/tomcat7/logs \
               --account_export=ACCOUNT_ID
```

## Lower-level commands

### Exporting account data
 
```
kpm account --export=ACCOUNT_ID --killbill-api-credentials=bob lazar --killbill-credentials=admin password --killbill-url=http://127.0.0.1:8080
```

* Replace `ACCOUNT_ID` with the account id (UUID) of a problematic account.
* Update `--killbill-api-credentials`, `--killbill-credentials` and `--killbill-url` as needed.

### Exporting system information

```
kpm system --as-json --bundles-dir=/var/tmp/bundles --killbill-web-path=/var/tmp/tomcat/webapps/ROOT/
```

* Update `--bundles-dir` and `--killbill-web-path` as needed.

### Exporting config

```
kpm tenant_config --killbill-api-credentials=bob lazar --killbill-credentials=admin password --killbill-url=http://127.0.0.1:8080
```

* Update `--killbill-api-credentials`, `--killbill-credentials` and `--killbill-url` as needed.
