**Note:** Check the [configuration](https://github.com/sanjeevkpandit/pglistend/wiki/Configuration) first if you haven't already.

## Sample listener script file

Add/edit these lines in your listener script (for e.g. `listener.js`):

```javascript
module.exports = function(h) {
    const {throttle, debounce, query, log, error} = h;

    return {
        'channel_1': (payload) => {
            log('update: queued a refresh task');

            // Execute the query
            query('REFRESH MATERIALIZED VIEW vw_users_materialized')
            .then(() => log('vw_users_materialized: finished refreshing the materialized view'));
        },

        'channel_2': throttle((payload) => {
             log('update: queued a refresh task');

            // Execute the query
             query('REFRESH MATERIALIZED VIEW vw_search_materialized')
             .then(() => log('vw_search_materialized: finished refreshing the materialized view'));
         }, 3000, {'leading': false, 'trailing': true})
    };
};
```

## Helper functions

### throttle

Creates a throttled function that only invokes func at most once per every wait milliseconds. It uses Lodash's [throttle](https://lodash.com/docs#throttle) function.

```javascript
throttle(func, [wait=0], [options={}])
```

### debounce

Creates a debounced function that delays invoking func until after wait milliseconds have elapsed since the last time the debounced function was invoked. It uses Lodash's [debounce](https://lodash.com/docs#debounce) function.

```javascript
debounce(func, [wait=0], [options={}])
```

### query

Executes a sql query on connected database(s).

```javascript
query(sql, params)
```

### log

Logs message(s) in console.

```javascript
log(msg [, subst1, ..., substN])
```

### error

Logs error message(s) in console.

```javascript
error(msg [, subst1, ..., substN])
```
