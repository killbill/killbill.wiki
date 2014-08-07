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


