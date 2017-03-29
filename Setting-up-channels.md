**Note:** Check the [configuration](https://github.com/kabirbaidhya/pglistend/wiki/Configuration) first if you haven't already.

Add/edit these lines in your listener script (for e.g. `listener.js`):

```javascript
module.exports = function(h) {
    const {throttle, log, query} = h;

    return {
        'vw_users_m': throttle((payload) => {
            log('update: queued a refresh task');

            // Execute the query
            query('REFRESH MATERIALIZED VIEW vw_users_materialized')
            .then(() => log('vw_users_materialized: finished refreshing the materialized view'));
        }, 3000),

        'vw_search_m': throttle((payload) => {
             log('upd: queued a refresh task');
 
            // Execute the query
             query('REFRESH MATERIALIZED VIEW vw_search_materialized')
             .then(() => log('vw_search_materialized: finished refreshing the materialized view'));
         }, 3000, {'leading': false, 'trailing': true}),

        'vw_persons_m': (payload) => {
            log('upd: queued a refresh task');

            // Execute the query
            query('REFRESH MATERIALIZED VIEW vw_persons_materialized')
            .then(() => log('vw_persons_materialized: finished refreshing the materialized view'));
        }
    };
};
```

In the above script, there are three channels: `vw_users_m`, `vw_search_m`, `vw_persons_m` to refresh three different views. For each channel using the throttle, there are three parameters: function, waiting_time and options. 

Options could be 
- `{'leading': true}` Specify invoking on the leading edge of the timeout.
- `{'trailing': true}` Specify invoking on the trailing edge of the timeout.
- `{'leading': true, 'trailing': false}` Specify invoking only on the leading edge of the timeout.
- `{'leading': false, 'trailing': true}` Specify invoking only on the trailing edge of the timeout.
- `{'leading': true, 'trailing': true}` Specify invoking on both the leading and trailing edge of the timeout.

[Click here](https://lodash.com/docs#throttle) for more details about the throttle.

The` REFRESH` query is executed in the following order.
* `vw_users_m`: The first request is executed and waits for 3 seconds to execute another request. Any other requests within that 3 seconds will not be executed. After 3 seconds, the next first request will be executed. In this case, `leading = true` and `trailing = false`.
* `vw_search_m`: It waits for 3 seconds after the first request and the last request within that time interval is executed. In this case, `leading = false` and `trailing = true`.
* `vw_persons_m`: For every `notify` request, the query is executed. 
