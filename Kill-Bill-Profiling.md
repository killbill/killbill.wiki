# Profiling Setup


Kill Bill has some built in support to profile incoming calls. The mechanism is based on HTTP headers that need to be set to specify what needs to be profiled, and as a result, a new HTTP header is returned.

In order to return profiling information, one needs to add the HTTP header `X-Killbill-Profiling-Req` and specify which calls should be instrumented: Today we support either:
* JAXRS : The HTTP call will be returned with the time spent in the call. 
* API : Any Kill Bill API call will be returned with the time spent in the call
* DAO : Any Kill Bill DAO (request to database) call will be returned with the time spent in the call
* DAO_DETAILS : Any Kill Bill DAO (request to database) call along with specifics about time time spent for audit/history and caching will be returned with the time spent in the call
* DAO_CONNECTION: The time spent trying to acquire a database connection
* GLOCK: The time spent trying to acquire the global (`Account`) lock
* PLUGIN : Any Kill Bill call spent when calling a plugin will be returned with the time spent in the call


## JAXRS Profiling

The time is extracted from a [jersey filter](https://github.com/killbill/killbill/blob/killbill-0.19.3/profiles/killbill/src/main/java/org/killbill/billing/server/filters/ProfilingContainerResponseFilter.java#L53), so it should be very close to the time spent into the JAXRS application handler, not taking into account the time spent in the container itself -- jetty, tomcat, ...

## API Profiling

We are relying on AOP to profile each of our api calls. We are injecting a [guice AOP module](https://github.com/killbill/killbill/blob/killbill-0.19.3/util/src/main/java/org/killbill/billing/util/glue/KillbillApiAopModule.java#L49) to profile each of our api call. The time returned does not include the extra time spent to dispatch the request using the AOP handler.

In addition, there is another [AOP module](https://github.com/killbill/killbill/blob/killbill-0.19.3/util/src/main/java/org/killbill/billing/util/glue/KillBillShiroAopModule.java#L45) that is used to validate the user has the right set of permissions to execute this call. Since this occurs prior we do the profiling this time is currently not included in the profiling of the api call.

Finally when making api calls from plugins, there may be also a small overhead to go through OSGI layer and this time is also not included.

## DOA Profiling

Most of the requests issued from Kill Bill Dao (e.g `DefaultPaymentDao`) classes follow the same mechanism:
1. A transaction is started by calling the `execute` method of the [EntitySqlDaoTransactionalJdbiWrapper](https://github.com/killbill/killbill/blob/killbill-0.19.3/util/src/main/java/org/killbill/billing/util/entity/dao/EntitySqlDaoTransactionalJdbiWrapper.java#L84). Here we create a `Handle`, essentially retrieving a database connection. The time taken to get the connection can be profiled by using the `DAO_CONNECTION` mask.
2. Then, a jdbi transaction is started using cglib, and this transaction is actually run through a series of handlers, such as our [RestartTransactionRunner](https://github.com/killbill/killbill-commons/blob/killbill-commons-0.21.6/jdbi/src/main/java/org/killbill/commons/jdbi/transaction/RestartTransactionRunner.java). This extra time, is not being measured by our profiling layer.
3. Finally, for each sql operation within the transaction, we also proxy the calls using the java `Proxy` mechanism, and so all those calls are funneled trough the associated [invocation handler](EntitySqlDaoWrapperInvocationHandler), and this is where the timing associated to the `DAO` (and `DAO_DETAILS`) mask is taken.

Note that the profiling time reported by the `API` mask -- since it supersedes  all dao calls-- will include everything described above. Therefore it is possible to see an api that would only make a dao call take slightly longer than the dao call itself.

The `DAO` mask will take the total time it takes to run the invocation handler invoke method. Because there are several paths, we also include the option to return `DAO_DETAILS`:

In most cases we will have a profiling entry `DAO_DETAILS:<method> (raw)` that only profiles the call requested.

* In the case of an insert, update, deletion, the code will also update audit logs, and history table. In this case, we will also see a profiling entry `DAO_DETAILS:<method> (history/audit)` that will return the time it took to create the additional records in these tables. 

* In the case of a cacheable query -- e.g return a `record_id` associated to an object `uuid`, we may return the result from the cache and so this is the only case where `DAO_DETAILS:<method>:raw` will not be printed.

* In all other cases, the `DAO_DETAILS:<method> (raw)` should match the `DAO:<method>` time.

## GLOCK Profiling

The `GLOCK` mask will simply output the time it took to grab the database lock associated with a given `Account` -- the only kind of global lock currently supported in kill Bill.

## PLUGIN Profiling

This mask can be used to profile the time it takes for Kill Bill to make calls to a given plugin using a given plugin api. Here again, such plugin calls are being proxied using the `Proxy` mechanism, and the timing is taken from the [invocation handler](https://github.com/killbill/killbill-platform/blob/killbill-platform-0.37.7/osgi/src/main/java/org/killbill/billing/osgi/ContextClassLoaderHelper.java#L106).

The information will contain the name of the plugin api class and the method being invoked.

## Example

As a result, Kill Bill will return a json object containing the hierarchy for the calls along with the time spent in uSec.

Example (Note the piping to extract the response header, and format the json nicely):

```
curl -v \
> -u admin:password \
> -H "X-Killbill-ApiKey: Perico" \
> -H "X-Killbill-ApiSecret: Princess" \
> -H "Content-Type: application/json" \
> -H "X-Killbill-CreatedBy: demo" \
> -H 'X-Killbill-Profiling-Req: JAXRS,API,DAO,DAO_DETAILS,DAO_CONNECTION,GLOCK' \
> "http://127.0.0.1:8080/1.0/kb/paymentMethods/3dd4e9d3-2be3-4bf2-b1e4-64a1785afd53" 2>&1 \
> | grep 'X-Killbill-Profiling-Resp' \
> | awk '{$1=$2=""; print $0}' \
> | jq '.'
```

Response:

```
{
  "rawData": [
    {
      "name": "JAXRS:1.0/kb/paymentMethods/3dd4e9d3-2be3-4bf2-b1e4-64a1785afd53",
      "durationUsec": 7654,
      "calls": [
        {
          "name": "API:getPaymentMethodById",
          "durationUsec": 4158,
          "calls": [
            {
              "name": "DAO_CONNECTION:get",
              "durationUsec": 60
            },
            {
              "name": "DAO:PaymentMethodSqlDao: getById",
              "durationUsec": 1371,
              "calls": [
                {
                  "name": "DAO_DETAILS:PaymentMethodSqlDao (raw): getById",
                  "durationUsec": 1364
                }
              ]
            }
          ]
        },
        {
          "name": "API:getAccountById",
          "durationUsec": 2593,
          "calls": [
            {
              "name": "API:getAccountById",
              "durationUsec": 2462,
              "calls": [
                {
                  "name": "API:getAccountByRecordIdInternal",
                  "durationUsec": 2408,
                  "calls": [
                    {
                      "name": "DAO_CONNECTION:get",
                      "durationUsec": 40
                    },
                    {
                      "name": "DAO:AccountSqlDao: getByRecordId",
                      "durationUsec": 877,
                      "calls": [
                        {
                          "name": "DAO_DETAILS:AccountSqlDao (raw): getByRecordId",
                          "durationUsec": 872
                        }
                      ]
                    }
                  ]
                }
              ]
            }
          ]
        },
        {
          "name": "API:getAccountAuditLogs",
          "durationUsec": 6
        }
      ]
    }
  ]
}
```


We can see that for each mask there is some profiling data and such data retains the struture of the calls being made.


# Client Side

The ruby client library (https://github.com/killbill/killbill-client-ruby) has been extended to support profiling data. By passing a additional options the library will send the correct header to Kill Bill and capture the resulting information.

Currently, only JAXRS profilingData will be requested and returned for simplification.

In the example below `per_thread_profiling_data` will contain the timing for the various calls, which in that scenario would be `post:/1.0/kb/payments/uuid` and `get:/1.0/kb/payments/uuid:`. The provided hash will contain one key per call and the values will be an array of timing data expressed in uSec:

```
# Add the :profilingData option 
per_thread_profiling_data = {}
options = {:username => 'admin', :password => 'password', :profilingData => per_thread_profiling_data}
res = auth_capture_task.op_create_capture(payment_id, ext_key, amount, currency, username, options)
```

Note that ruby client gem will not make any attempt to synchronize access the the profiling_data map, when multiple threads are making calls. It is recommended to use per_thread data and potentially merge the results from the different threads at the end.


# Tips and tricks

* In most cases, the client will be a bottleneck. Make sure to watch the number of sockets in `TIME_WAIT` (`watch 'netstat -an | grep 8080 | grep WAIT | wc -l'`) and speed up the recycling process:
```
echo 2 > /proc/sys/net/ipv4/tcp_fin_timeout
echo 15000 65000 > /proc/sys/net/ipv4/ip_local_port_range
echo 1 > /proc/sys/net/ipv4/tcp_tw_recycle
echo 1 > /proc/sys/net/ipv4/tcp_tw_reuse
```
* On the server side, check the expected concurrency level by watching the number of sockets in `ESTABLISHED` (`watch 'netstat -an | grep 8080 | grep EST | wc -l'`)
* Make sure to allocate enough database (`org.killbill.dao.maxActive` / `org.killbill.billing.osgi.dao.maxActive`) and plugin (`org.killbill.payment.plugin.threads.nb`) threads. Check your container thread pool too (e.g. `conf/server.xml` for Tomcat)
* Use tools like Siege (http://www.joedog.org/siege-home/) to verify your basic setup: `siege -b -t30S -c100 http://127.0.0.1:8080/1.0/kb/test/clock` should yield at least 5k req./s.
* If Shiro is spending too many CPU cycles for authentication, lower the default number of iterations (e.g. `org.killbill.server.multitenant.hash_iterations=2000`).
* When using YourKit, turn off probes (especially the database ones). They cause a significant slowdown.
* Allow a warm-up period, before starting a full test, to avoid contention in the JRuby JIT.

# Performance and Load Tests

## Integration Tests

The integration [integration test repo](https://github.com/killbill/killbill-integration-tests) allows to run load tests against a running instance of killbill. The [README](https://github.com/killbill/killbill-integration-tests/blob/master/README.md) has a section to explain how they work.

Note: It is difficult to rely on single process MT threaded ruby script to generate enough load.

## GNU parallel: simple load testing script

Another way to generate load is to rely on `GNU parallel`:

```
seq 0 500 | parallel -j10 --no-notice -u ./perf_test.sh
```

Where `perf_test.sh` is:

```
iteration_id=$1

echo "===> Starting $iteration_id"

account_id=$(curl -v \
                  -X POST \
                  -u admin:password \
                  -H 'Content-Type: application/json' \
                  -H 'X-Killbill-ApiKey: bob' \
                  -H 'X-Killbill-ApiSecret: lazar' \
                  -H 'X-Killbill-CreatedBy: creator' \
                  --data-binary "{\"name\":\"john\",\"email\":\"profiling@example.com\",\"externalKey\":\"perf-$RANDOM-$RANDOM-$RANDOM\",\"currency\":\"USD\"}" \
                  http://127.0.0.1:8080/1.0/kb/accounts 2>&1 | grep Location | awk '{print $3}' | awk -F'/' '{print $7}')

account_id=$(tr -dc '[[:print:]]' <<< "$account_id")

curl  \
     -X POST \
     -u admin:password \
     -H 'Content-Type: application/json' \
     -H 'X-Killbill-ApiKey: bob' \
     -H 'X-Killbill-ApiSecret: lazar' \
     -H 'X-Killbill-CreatedBy: creator' \
     --data-binary '{"pluginName":"YOUR-PLUGIN","pluginInfo":{"properties":[{"key":"type","value":"CreditCard","isUpdatable":false},{"key":"ccType","value":"visa","isUpdatable":false},{"key":"ccName","value":"A Smith","isUpdatable":false},{"key":"email","value":"foo@bar.com","isUpdatable":false},{"key":"ccExpirationMonth","value":"03","isUpdatable":false},{"key":"ccExpirationYear","value":"2016","isUpdatable":false},{"key":"ccVerificationValue","value":"222","isUpdatable":false},{"key":"address1","value":"lskdjf","isUpdatable":false},{"key":"address2","value":"","isUpdatable":false},{"key":"city","value":"sdfsdfsff","isUpdatable":false},{"key":"ccFirstName","value":"sdfsdf","isUpdatable":false},{"key":"ccLastName","value":"fdsfdsf","isUpdatable":false},{"key":"zip","value":"23812","isUpdatable":false},{"key":"country","value":"USA","isUpdatable":false},{"key":"state","value":"CA","isUpdatable":false},{"key":"ccNumber","value":"4111111111111111","isUpdatable":false}]}}' \
     "http://127.0.0.1:8080/1.0/kb/accounts/${account_id}/paymentMethods?isDefault=true" > /dev/null 2>&1


curl  \
     -X POST \
     -u admin:password \
     -H 'Content-Type: application/json' \
     -H 'X-Killbill-ApiKey: bob' \
     -H 'X-Killbill-ApiSecret: lazar' \
     -H 'X-Killbill-CreatedBy: creator' \
     --data-binary '{"transactionType":"AUTHORIZE","amount":"10","currency":"USD"}' \
     "http://127.0.0.1:8080/1.0/kb/accounts/${account_id}/payments" > /dev/null 2>&1

echo "===> Finished $iteration_id"
```

Note that on a single machine, this client-side script will most likely be the bottleneck (spawning the processes takes too much time). Use [JMeter](http://jmeter.apache.org/) instead (see [[JMeter setup]]).

## Getting data out of Kill Bill

### Logs

```
tail -f killbill.out | grep -iE 'ERR|WARN|TestResource|Clock'
```

### Stack traces

Use [mjprof](https://github.com/AdoptOpenJDK/mjprof):

```
java -jar target/mjprof-1.0.jar jmx/127.0.0.1:8989/.ncontains/name,RMI TCP/.ncontains/name,RMI Reaper/.ncontains/name,RMI RenewClean/.ncontains/name,RMI Scheduler/.ncontains/name,jruby-restarter/.ncontains/name,com.google.inject.internal.util.$Finalizer/.ncontains/name,Finalizer/.ncontains/name,Reference/.ncontains/name,FelixStartLevel/.ncontains/name,FelixDispatchQueue/.ncontains/name,http-nio-8080/.ncontains/name,Abandoned connection cleanup thread/.ncontains/name,CM Event Dispatcher/.ncontains/name,CM Configuration Updater/.ncontains/name,SCR Component Actor/.ncontains/name,Timer-/.ncontains/name,telnetconsole.Listener/.ncontains/name,O worker /.ncontains/name,O boss /.ncontains/name,NioBlockingSelector/.ncontains/name,Signal Dispatcher/.ncontains/name,main/.ncontains/name,JMX server connection timeout/.ncontains/state,WAITING/.sort/state/
```