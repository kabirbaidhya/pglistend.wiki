
This is a step-by-step walk through to get started with `pglistend`. 

First of all, install `pglistend` globally in your system using [npm](https://www.npmjs.com/)
```bash
$ npm install -g pglistend
```

Now setup the daemon using `pglisten`. Note that you need `sudo` access as it needs to register a new systemd daemon service your system.
```bash
$ sudo pglisten setup-daemon
```

You should see similar output: 
```
Setup - pglistend - Postgres LISTEN Daemon
---------------------------------------------------
- Ensure pglistend is installed
> npm list -g pglistend
| /usr/local/lib
| └── pglistend@0.0.2-0
| 

> which pglisten
| /usr/local/bin/pglisten

- Create directory /etc/pglistend
> mkdir -p /etc/pglistend

- Write to file /etc/pglistend/listener.js
- Write to file /etc/pglistend/config.yml
- Write to file /etc/systemd/system/pglistend.service
- Enable the service
> systemctl enable pglistend

- Check status
> systemctl is-enabled pglistend
| enabled

> systemctl status pglistend
| ● pglistend.service - pglistend - Postgres LISTEN Daemon
|    Loaded: loaded (/etc/systemd/system/pglistend.service; enabled; vendor preset: enabled)
|    Active: inactive (dead) (Result: exit-code) since Mon 2016-07-04 02:45:29 NPT; 10h ago
|  Main PID: 1148 (code=exited, status=1/FAILURE)
| 
| Jul 04 02:45:29 leapfrog systemd[1]: pglistend.service: Unit entered failed state.
| Jul 04 02:45:29 leapfrog systemd[1]: pglistend.service: Failed with result 'exit-code'.
| Jul 04 02:45:29 leapfrog systemd[1]: pglistend.service: Service hold-off time over, scheduling restart.
| Jul 04 02:45:29 leapfrog systemd[1]: Stopped pglistend - Postgres LISTEN Daemon.
| Jul 04 02:45:29 leapfrog systemd[1]: pglistend.service: Start request repeated too quickly.
| Jul 04 02:45:29 leapfrog systemd[1]: Failed to start pglistend - Postgres LISTEN Daemon.

All done!!
Please manually edit the configuration file /etc/pglistend/config.yml. 
And finally start the service using systemctl start pglistend.
```

The setup has just registered and enabled the daemon in your system and it will automatically be loaded by default when your system boots along with other services.

But since you haven't configured it yet. It's not runnable right now. 

But before we configure it let's create a test database in postgresql.

```sql
CREATE DATABASE test_pglistend;
```

Let's create a new table on it. 
```sql
CREATE TABLE users (
    id serial primary key, 
    name varchar, 
    email varchar
);
```

Now that we've created a table, we will create a function that would send notifications to the daemon using postgres [`NOTIFY`](https://www.postgresql.org/docs/9.1/static/sql-notify.html).

```
CREATE OR REPLACE FUNCTION notify_table_update() RETURNS trigger AS 
$$
DECLARE
    id bigint;
BEGIN
    IF TG_OP = 'INSERT' OR TG_OP = 'UPDATE' THEN
        id = NEW.id;
    ELSE
        id = OLD.id;
    END IF;
    --
    -- Send notifications to the clients listening on channel 'update'
    --
    PERFORM pg_notify('update',
        json_build_object(
            'table', TG_TABLE_NAME,
            'id', id,
            'opr', TG_OP
        )::text
    );
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

This is a basic function that will trigger `NOTIFY` to channel 'update'. So, every client listening to this channel will receive the notification. And, note that we are sending the payload encoded in JSON using `json_build_object` which allows us to send any kind of data.

Now, we'll need to add `TRIGGERS` on the table to execute this function every time data is manipulated in the table. 
We'll trigger the notification for all `INSERT`, `UPDATE` `DELETE` operations

```sql
DROP TRIGGER users_update ON users;
CREATE TRIGGER users_update AFTER UPDATE ON users FOR EACH ROW EXECUTE PROCEDURE notify_table_update();

DROP TRIGGER users_insert ON users;
CREATE TRIGGER users_insert AFTER INSERT ON users FOR EACH ROW EXECUTE PROCEDURE notify_table_update();

DROP TRIGGER users_delete ON users;
CREATE TRIGGER users_delete AFTER DELETE ON users FOR EACH ROW EXECUTE PROCEDURE notify_table_update();
```

Now we have setup a test database to fire `NOTIFY` messages everytime data is updated in the database. 
Let's configure `pglistend` to use this database and listen to the channel we've just created. 

### Configuring pglistend

Let's create a listener script in which we'll register handlers the channels we are listening to. 
Above we have sent the notifications to channel `update` so we'll register a callback for this channel now.
For now we are just doing a `console.log` whenever we receive a notification.

```javascript
module.exports = {
    // Handler for the channel 'update'
    'update': function(payload) {
        console.log('Invoked with payload', payload);
    }
};
```

Save this file where ever you want. Here I'll save it to `/home/kabir/test-listener.js`.

Now open the config file `/etc/pglistend/config.yml` and update the parameters:

```yml
# postgresql connection
connection:
    user: 'YOUR_USERNAME'
    password: 'YOUR_PASSWORD'
    database: 'test_pglistend'
    port: 5432
    max: 10

# channels to LISTEN to
channels: [update]

# list of listener scripts
scripts:
    - /etc/pglistend/listener.js
    # Our listener script file
    - /home/kabir/test-listener.js
```

Make sure you've replaced the `YOUR_USERNAME` & `YOUR_PASSWORD` with your credentials. 
And also update the full path to the listener script that we've just created under `scripts`.

Now that've configured every thing it's time to start the daemon.

You can do that using
```bash
$ sudo systemctl start pglistend
```

As this is a background process we need to check the logs to make sure it is working as expected. 

