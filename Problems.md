# <a id=2cc>Fixing Problems</a> #

These are some footnotes and additional details that would’ve mostly been a
distraction should they’ve occurred in the main body of the text.


## <a id=b27>Port Number Not Allowed in `ALLOWED_HOSTS`</a> ##

Regardless of whether or not you’re using a port number in the URL to access
your Signbank instance (e.g. `http://stssignbank.webtrick.se:8080/`) no port
number may be present in the `ALLOWED_HOSTS` setting (in the config file
`signbank/settings/production.py`).

If you mistakenly do add a port number to this setting, then Django will still
happily start for you, but when you try to loading the corresponding web page
you will a `ERROR 400: Bad Request.` error:


## <a id=a7b>Correcting Faulty Web Page Name in the Database</a>

By default, when initializing a new database, there's a faulty home page name
set which needs to be fixed.

If this is not set properly then links to comments will not work, but you’ll
instead get redirected to whatever site is set in the database. (There might be
other effects as well, but this is the only thing I’ve seen so far.) In my case
this meant that when I clicked on a comment (top right, on the “Home” page) I
was redirected to:

```
https://example.com/comments/cr/9/6/#c1
```

Instead of the expected:

```
https://signbank.ling.su.se/comments/cr/9/6/#c1
```

Which was pretty useless.

One way to fix this problem is to dump the database to a text file, then change
the value in the dump and restore the database from the dumped file.

``` sh
cd signbank
sqlite3 signbank.db .dump >signbank.db.dump.txt
```

Thereafter, open the file `signbank.db.dump.txt` in your favorite editor and
find the following line (where <domain> is whatever your current configuration
is, by default it is `example.com`).

```
INSERT INTO django_site VALUES(1,'<domain>','<domain>');
```

Replace <domain> with your site’s domain name (that could be `localhost:8000`
if you’re running it locally, or `signbank.ling.su.se` if your running a server
installation of your own, or anywhere in between).


## <a id=e9c>List Django Subcommands</a> ##

To list the subcommands available with `bin/develop.py` and `bin/production.py`
use the `help` subcommand, like so:

``` sh
python bin/develop.py help
```

Additional information for each subcommand can be obtained using:

``` sh
python bin/develop.py help SUBCOMMAND
```

## <a id=d4f>`compilemessages` Fail (`CommandError: Can't find msgfmt.`)</a> ##

If you, upon trying to run `compilemessages` (to bring in translations), get
the following error message:

```
$ bin/develop.py compilemessages --locale sv
CommandError: Can't find msgfmt. Make sure you have GNU gettext tools 0.15 or newer installed.
```

You probably need to install the GNU GetText Apt package, like so:

```
sudo apt install gettext
```


## <a id=e02>`makemigrations` Fail (`cannot import name 'ugettext_lazy'`)</a> ##

When I ran `python bin/develop.py makemigrations` I got a stack dump ending in
the following error message.

```
ImportError: cannot import name 'ugettext_lazy' from 'django.utils.translation'
```

It turns out that me installing `django-debug-toolbar` also pulled in a newer
version of Django, so that any subsequent commands will use that rather than
the truly ancient version 1.11 listed in `requirements.txt`. – Now this did not
make my Django happy!

Wiping out my virtual environment and re-installing everything except
`django-debug-toolbar`, resul

``` sh
rm -r venv/
virtualenv -ppython3 venv
source venv/bin/activate
pip install -r requirements.txt
python bin/develop.py makemigrations
```

Also failed, but resulted in a new error:

```
ImportError: cannot import name 'Iterator' from 'collections
```

Googling error message revealed that “The Iterable abstract class was removed
from collections in Python 3.10.” (see this [Stack Overflow answer](https://stackoverflow.com/a/72032097/351162)). And so
I installed `python2` on my system and re-installed using Python using that.
(This took a couple of tries, during which I error messages indicated that I’d
also need the `python2-pip-whl` and `python2-setuptools-whl` packages, but for
simplicity’s sake I’ll just skip describing that here.)

``` sh
rm -r venv/
sudo apt install python2 python2-pip-whl python2-setuptools-whl
virtualenv -ppython2 venv
source venv/bin/activate
pip install wheel                        # if install fails
pip install -r requirements.txt
python bin/develop.py showmigrations
```

In the end this failed. :(


## <a id=b72>Fix `unapplied migration(s)` warning on startup</a> ##

Sometimes you can get the following error message on startup:

``` console
$ python bin/production.py runserver 0.0.0.0:8080
Performing system checks...

System check identified no issues (0 silenced).

You have 9 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, dictionary, guardian, notifications, video.
Run 'python manage.py migrate' to apply them.

August 20, 2020 - 12:00:19
Django version 2.2.11, using settings 'signbank.settings.production'
Starting development server at http://0.0.0.0:8080/
Quit the server with CONTROL-C.
```

In these cases, press Ctrl-C, then run:

``` sh
python bin/develop.py migrate
```

When its running you should see something like:

```
Operations to perform:
Apply all migrations: admin, auth, contenttypes, dictionary, django_comments, django_summernote, flatpages, guardian, notifications, reversion, sessions, sites, tagging, video
Running migrations:
Applying admin.0003_logentry_add_action_flag_choices... OK
Applying auth.0009_alter_user_last_name_max_length... OK
Applying auth.0010_alter_group_name_max_length... OK
Applying auth.0011_update_proxy_permissions... OK
Applying dictionary.0002_auto_20200125_1039... OK
Applying guardian.0002_generic_permissions_index... OK
Applying notifications.0007_add_timestamp_index... OK
Applying notifications.0008_index_together_recipient_unread... OK
Applying video.0002_auto_20200125_1039... OK
```

## <a id=ea0>Installing an Older Pip Package</a> ##

When installing the Isof Signbank (which forked from the FinSL-signbank in
January 2018) for the purpose of upgrading it, I needed some install some truly
ancient Django packages for it to work. Just installing packages with pip,
without specifying the version number automatically pulls in the latest
versions and their dependencies – i.e. upgrades Django to the latest version as
well, something that did not play well with the signbank in question.

``` sh
pip install django-debug-toolbar==1.9
```


## <a id=c0a>Checking Out a Different Branch in Git</a> ##

When you `clone` a Git repository only the default branch of that repository is
downloaded. Some repositories (such as the [Isof Signbank](https://github.com/ISOF-ITD/FinSL-signbank)) have multiple
branches. If you want to install one of the alternative branches you’ll have to
switch to that branch before going any further.

After cloning you can list the branches using:

``` sh
git branch -a
```

And to switch to a branch, use:

``` sh
git checkout BRANCH-NAME
```


## <a id=678>Converting a MariaDB Database Dump to SQLite</a> ##

If you need to convert a MariaDB database dump to something compatible with
SQLite then fetch the [`mysql2sqlite`](https://github.com/dumblob/mysql2sqlite/blob/master/mysql2sqlite) script from GitHub, then use (I found
this via the comments of this [Stack Overflow answer](https://stackoverflow.com/a/13871628/351162)):

``` sh
./mysql2sqlite FILE.sql.dump.txt >|FILE.sqlite.dump.txt
```

<!--[eof]-->
