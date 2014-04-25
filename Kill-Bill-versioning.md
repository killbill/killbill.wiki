Kill Bill being at its core a platform to build billing and payment systems, it is built out of dozens of libraries. For maximum flexibility, all of these dependencies are independently versioned. Fortunately, as a Kill Bill user or plugin developer, you only need to worry about a small subset.

## Kill Bill server

The development team uses odd minor numbers for developing new features (0.9.x, 0.11.x, etc.). Use only even minor numbers (0.8.x, 0.10.x, etc.) in production.

| Version | Description |
| ------- | ----------- |
| 0.11.x  | Current dev version, do NOT use in production |
| 0.10.x  | Current stable version |
| 0.8.x   | Previous stable version, users should upgrade to 0.10.x |

* Previous versions are EOL
* Database DDL files for each version can be found [here](http://docs.kill-bill.org/schema.html)
* Pre-built wars are published on [Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.kill-bill.billing%22%20AND%20a%3A%22killbill-server%22)

See our [user guide](http://docs.kill-bill.org/userguide.html) for more details on installation and configuration.

## Kaui (Kill Bill admin ui)

### Rails mountable engine

The development team uses odd minor numbers for developing new features (0.5.x, 0.7.x, etc.). Use only even minor numbers (0.6.x, 0.8.x, etc.) in production.

| Version | Description |
| ------- | ----------- |
| 0.6.x   | Current stable version |

* Stable versions of Kaui are compatible with stable versions of Kill Bill

See our [README](https://github.com/killbill/killbill-admin-ui/blob/master/README.md) for more details on installation and configuration.

### Standalone application

If you don't currently have a Rails installation and/or don't need to use Kaui as a mountable engine, we have started releasing self-contained wars you can deploy similar to Kill Bill.

| Version | Description |
| ------- | ----------- |
| 0.0.1   | Current dev version (compatible with 0.10.x) |

* This is a new project which hasn't been released to production yet
* Pre-built wars are published on [Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.kill-bill.billing.kaui%22%20a%3A%22kaui-standalone%22)

See our [README](https://github.com/killbill/killbill-admin-ui-standalone/blob/master/README.md) for more details.

## Client APIs

### Ruby

The development team uses odd minor numbers for developing new features (0.7.x, 0.9.x, etc.). Use only even minor numbers (0.6.x, 0.8.x, etc.) in production.

| Version | Description |
| ------- | ----------- |
| 0.7.x   | Current dev version |
| 0.6.x   | Current stable version |

* Stable versions are compatible with stable versions of Kill Bill

### Java

The development team uses odd minor numbers for developing new features (0.1.x, 0.3.x, etc.). Use only even minor numbers (0.2.x, 0.4.x, etc.) in production.

| Version | Description |
| ------- | ----------- |
| 0.1.x   | Current dev version |
| 0.0.x   | Current stable version |

* Stable versions are compatible with stable versions of Kill Bill

## Plugin APIs

* Javadocs can be found [here](http://docs.kill-bill.org/javadoc/)