# Configuration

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

NOTE: Every time you alter/modify the configuration parameter you need to `restart` the daemon: 
```bash
sudo systemctl restart pglistend
```
In case it is not yet started you can do: 
```bash
sudo systemctl start pglistend
```