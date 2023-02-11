# <a id=533>Talking to the Database</a> #

To connect to most databases you'll need: The database *server name* (and *port
number* if the database server isn't using the default `3306` port), the
*database name,* plus your own *login name* and *password*. Which database a
Signbank instance talks to is configured in the config file
`signbank/settings/settings_secret.py`, in the `DATABASES` setting.


## <a id=f96>Verifying a Database Connection</a> ##

In order to verify that you have all the correct information to connect so
server you can test some of the information independently.

**Verifying *server name* and *port number*:** E.g. with only the *server name*
(and *port number*) you can try to fetch to the corresponding URL
(`http://SERVER-NAME:PORT`) using `wget`, or use a browser and try to loading
that URL. (If it works you'll see some weird binary data flash by in the
browser, and the `wget` should fetch you a file containing some random bitnoise
containing the string `MariaDB` or similar.)

**Verifying *database name* (and user details):** When you know the server name
(and port) you should be able to connect using the MariaDB client and have a
look at the available databases with the command: `mysql -h'SERVER' -P'PORT'
-u'USER' -p'PASSWORD'`. This should give you a database connection, after which
`show databases;` will list the databases available on the server:

``` console
MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| teckensprak        |
+--------------------+
4 rows in set (0.034 sec)
```


## <a id=52c>Backup Database</a> ##

To create a database backup use:

``` sh
mysqldump -h'SERVER-NAME' -P'PORT' -u'USER' -p'PASSWORD' DB-NAME >FILE.sql
```


## <a id=73d>Restore Database</a> ##

**SQLite:** If you're using SQLite, you need to use the `sqlite3` command to
restore your database from dump file. (See also ‘[Converting a MariaDB Database
Dump to SQLite](Problems#678)’.)

``` sh
sqlite3 SQLITEDB.db <SQLITEDB.dump.txt
```


<!--[eof]-->
