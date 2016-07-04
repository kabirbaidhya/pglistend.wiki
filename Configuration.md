### Configuration file
The configuration is loaded from `/etc/pglistend/config.yml` file which looks like this: 

```yml
# postgresql connection
connection:
    user: 'YOUR_USERNAME'
    database: 'DATABASE'
    password: 'PASSWORD'
    port: 5432
    max: 10

# channels to LISTEN to
channels: [CHANNEL_1, CHANNEL_2]

# list of listener scripts (javascript)
scripts:
    - /etc/pglistend/listener.js
#   You can add other scripts
#    - path/to/another/listener.js
```

* **connection** parameters refer to the database connection parameters
* **channels** is a list of postgres channel names to `LISTEN` to
* **scripts** is a list of listener scripts that registers callbacks/handlers for the channels we're listening to. You can define here what actions are to be carried out when notification is received for any of the channels. 

### Listener scripts
To register a new listener script you can create a new javascript file like this:

```javascript
module.exports = {
    // Register a handler function on a channel that should be triggered
    // whenever any notification is received on that channel from 
    // postgres using `NOTIFY`.
    'channel_1': function(payload) {
        // Do something
    },

    'channel_2': function(payload) {
        // Do something else
    }
};
```
You can save this script where ever you want. But you need to add a new entry in the config yml file under the `scripts` like this: 

```yml
# list of listener scripts (javascript)
scripts:
    - /etc/pglistend/listener.js
    - path/to/new/listener-script.js
```

**NOTE: Every time you alter the configuration you need to reload the daemon using:**

```bash
sudo systemctl restart pglistend
```
In case it is not yet started you can do: 
```bash
sudo systemctl start pglistend
```