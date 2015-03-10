# Profiling Setup


Kill Bill has some built in support to profile incoming calls. The mechanism is based on HTTP headers that need to be set to specify what needs to be profiled, and as a result, a new HTTP header is returned.

In order to return profiling information, one needs to add the HTTP header `X-Killbill-Profiling-Req` and specify which calls should be instrumented: Today we support either:
* JAXRS : The HTTP call will be returned with the time spent in the call
* API : Any Kill Bill API call will be returned with the time spent in the call
* DAO : Any Kill Bill DAO (request to database) call will be returned with the time spent in the call
* DAO_DETAILS : Any Kill Bill DAO (request to database) call along with specifics about time time spent for audit/history and caching will be returned with the time spent in the call
* PLUGIN : Any Kill Bill call spent when calling a plugin will be returned with the time spent in the call

As a result, Kill Bill will return a json object containing the hierarchy for the calls along with the time spent in uSec.

Example (Note the piping to extract the response header, and format the json nicely):

```
> curl  -v \
        -X POST \
        -u admin:password  \
        -H 'Content-Type: application/json' \
        -H 'X-Killbill-ApiKey:bob' \
        -H 'X-Killbill-ApiSecret:lazar' \
        -H 'X-Killbill-CreatedBy: creator' \
        -H 'X-Killbill-Profiling-Req: API'  \
        --data-binary '{"transactionType":"AUTHORIZE","amount":"10","currency":"USD"}'  \
        "http://127.0.0.1:8080/1.0/kb/accounts/fff45ead-9d2a-4ca0-bc8c-c9a1be32eb0b/payments?pluginProperty=TEST_MODE%3DCONTROL" 2>&1 \
       | grep 'X-Killbill-Profiling-Resp' \
       | awk '{$1=$2=""; print $0}' \
       | python -mjson.tool
```



```
{
    "rawData": [
        {
            "durationUsec": 3548,
            "name": "API:getAccountById"
        },
        {
            "durationUsec": 171,
            "name": "API:checkCurrentUserPermissions"
        },
        {
            "durationUsec": 93460,
            "name": "API:createAuthorization"
        }
    ]
}
```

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
* Make sure to allocate enough database (`org.killbill.dao.maxActive`) and plugin (`org.killbill.payment.plugin.threads.nb`) threads. Check your container thread pool too (e.g. `conf/server.xml` for Tomcat)
* Use tools like Siege (http://www.joedog.org/siege-home/) to verify your basic setup: `siege -b -t30S -c100 http://127.0.0.1:8080/1.0/kb/test/clock` should yield at least 5k req./s.
* If Shiro is spending too many CPU cycles for authentication, lower the default number of iterations (e.g. `org.killbill.server.multitenant.hash_iterations=2000`).
* Make sure to bump the number of plugin threads (`org.killbill.payment.plugin.threads.nb`) and database connections (`org.killbill.dao.maxActive` / `org.killbill.billing.osgi.dao.maxActive`) - defaults are conservatively low.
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