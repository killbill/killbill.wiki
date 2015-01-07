1. Create a new CacheType in `@Cachable`.
2. Create a new cache loader in `org.killbill.billing.util.cache`. Make sure to extend `BaseCacheLoader` and reference your CacheType via `getCacheType()`. The loader should also be marked as `@Singleton`.
3. Register your new cache loader in the constructor of `EhCacheCacheManagerProvider`.
4. Configure your new cache in ehcache.xml.

You're all set! To start caching your SqlDao calls, mark your method as `@Cachable` and use `@CachableKey` in the method arguments to create the cache key.