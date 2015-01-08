# How To Create a New Cache
1. Create a new CacheType in `@Cachable`.
2. Create a new cache loader in `org.killbill.billing.util.cache`. Make sure to extend `BaseCacheLoader` and reference your CacheType via `getCacheType()`. The loader should also be marked as `@Singleton`.
3. Register your new cache loader in the constructor of `EhCacheCacheManagerProvider`.
4. Configure your new cache in ehcache.xml.

You're all set! To start caching your SqlDao calls, mark your method as `@Cachable` and use `@CachableKey` in the method arguments to create the cache key.

# Families of Caches

There are different types objects cached in Kill Bill:
* Id mapping caches (UUID -> Long); for e.g accountRecordId
* Audit logs
* Higher level resources (Tenant Catalog, Tenant OverdueConfig)

## Id mapping caches

The information cached is immutable and does not have to be synchronized across Kill Bill instances; in the worst case we have a cache miss on a specific instance, and then the cache will end up being populated.

The mapping info is implemented in `DefaultNonEntityDao`; the call first provides a `CacheController` which will look for cached info, and if not found call the corresponding CacheLoader. This one in turn will call back the `DefaultNonEntityDao` with a null `CacheController`, which will result in making the call to the database and populate the cache.

Also, there is some special logics in `EntitySqlDaoWrapperInvocationHandler` that will populate the cache when objects get created-- actually when they get retrieved the first time using `getById`. Since the pattern in Kill Bill is to retrieve store information using `getById` after object was created, this ends up populating the mapping cache.

## Audit logs

The information cached here is mutable and needs to be synchronized across different instances of Kill Bill. [This has not been implemented.](https://github.com/killbill/killbill/issues/247).

The logics to cache information happens in `EntitySqlDaoWrapperInvocationHandler`.

## Higher level resources

The information cached here is mutable and needs to be synchronized across different instances of Kill Bill. The code path is a bit more complex because:
* We are caching higher abstraction than what is actually inserted in the raw tables; for e.g we store strings in the `tenant_kv` table for the per tenant catalog and yet we cache the `VersionedCatalog` so that it does not have to rebuilt on each call.
* We need to take care of the multi-node implementation which means we need some form of cache invalidation.

There are different pieces for that puzzle-- let's look at the catalog, but this is simalar to overdue for the overdue config xml files:

In the catalog module, the service registers the `CacheInvalidationCallback` with the tenant module at `INIT_SERVICE`; this is required to make sure the tenant module which does not have dependency on the catalog can call catalog specific code to invalidate the entries when it detects some modifications. The per tenant catalog are cached in the catalog module in the `EhCacheCatalogCache`. The `EhCacheCatalogCache` offers the api to load and invalidate the cache.

In the util module we find the `TenantCatalogCacheLoader`; this is symmetrical with any other types of cache we discussed. The `TenantCatalogCacheLoader` is the one making the call to load information from disk. In that case this is slightly more complex because the `TenantCatalogCacheLoader` needs to return a higher level abstraction than the raw strings stored in disk, and the conversion requires some logic that exists in the catalog module. Since util does not have any dependency on the catalog module, the catalog module needs to also pass a `LoaderCallback` which knows how to make the transformation. Also note that the raw strings are loaded using the `TenantInternalApi` as opposed to just making a DAO call since the raw information lives in the tenant module.

The tenant module is where the raw information is stored. It provides 2 set of APIs:
* An `TenantInternalApi` which is used internally to initialize `CacheInvalidationCallback` and retrieve information without going through the  lower level cache magic in `EntitySqlDaoWrapperInvocationHandler`.
* A `TenantUserApi` which allows to store the raw data `addTenantKeyValue()`.
In addition it contains also a small service that listens periodically to broadcast notifications when a catalog for a given tenant has changed. This is implemented in `TenantCacheInvalidation` and the goal here is to invoked the invalidation callback.


