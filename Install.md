# <a id=e8c>Installation and Setup</a> #

This is a description of how to download and configure a signbank from scratch.
More information can also be found in the ‘[Installation][FinSL-Installation]’
chapter of the documentation for [FinSL-signbank][].

[FinSL-Installation]: https://finsl-signbank.readthedocs.io/en/latest/installation.html
[FinSL-signbank]: https://signbank.csc.fi/


## <a id=f8a>1. Download the Signbank Sources</a> ##

First, find the signbank you want to install and download it. There are a lot
of them on GitHub, and in this guide I’ll assume you’ll download it from there
(though most of the stuff below should apply to most signbanks, regardless of
where you downloaded it from).

Here I’ll fetch the Isof Signbank (*Isof* is an abbreviation for “Institutet
för språk och folkminnen” – a Swedish government agency):

``` sh
git clone https://github.com/ISOF-ITD/FinSL-signbank.git
```

There exists many Signbanks to choose from:

  * [Isof Signbank](https://github.com/ISOF-ITD/FinSL-signbank) ([website](https://frigg.isof.se/teckenlistan/dictionary/public/translation/))
  * [Stockholm University Signbank](https://github.com/zrajm/FinSL-signbank) ([website](https://signbank.ling.su.se/))
  * [Finnish Signbank](https://github.com/Signbank/FinSL-signbank.git) ([website](https://signbank.csc.fi/))
  * [The GitHub Signbank Organization](https://github.com/orgs/Signbank/repositories) (has a list of additional Signbanks)

**Note:** [Building a non-default branch.](Problems#c0a)


## <a id=281>2. Set Up Python *Virtual Environment*</a> ##

Before installing the necessary dependencies and running Django, you’ll
probably want to create a Python *virtual environment* for your Signbank. This
isolates the current project from the rest of your system and installs the
dependencies in the current directory (instead of system-wide). This if you
have multiple Django projects (such as different Signbanks) installed they will
be independent from each other and might (for example) use different
dependencies, or different versions of the same dependencies.

Once a virtual environment is initiated, all subsequent Signbank commands need
to be run in the same virtual environment. This means that when you come back
to continue working with a previously installed Signbank, you’ll need to
reinitialize the virtual environment, using `source venv/bin/activate`. (A
clear sign that you’re inside a virtual environment is the text ‘(venv)’ in
your shell prompt.)

As a reminder all below code snippets will start with the activation command
`source venv/bin/activate` even though you’ll only need to execute if you’re
not in a virtual environment (if you accidentally re-execute it, don’t worry,
the command does not have any effect if you’re already in a virtual
environment).

To create the virtual environment, go to the signbank directory (e.g.
`finsl-signbank`) and from there run:

``` sh
virtualenv -ppython3 venv      # alternative: python3 -m venv venv
source venv/bin/activate
```

Either the `virtualenv` or `venv` techniques should work interchangeably
(AFAIK). (The `virtualenv` command also makes sure the binary `python` is
linked to `python3` within the virtual environment – not sure if that’s the
case with `venv` though.)

I got into a situation where I wasn’t installed venv, and on a machine where I
wasn’t admin, in which case I managed to get by just fine using `virtualenv`
(which *was* installed).


## <a id=c40>3. Install Required Python Modules</a> ##

``` sh
source venv/bin/activate
#pip install wheel                        # if install fails
pip install -r requirements.txt
pip install django-debug-toolbar          # need for db later
pip install docutils
```

**Note:** If you get the error `error: invalid command 'bdist_wheel'` when
installing the requirements, this might be solved by first installing the
Python module `wheel`. (This was not needed on Lubuntu 22.04.)

The above commands will install all the Python modules specified in
`requirements.txt` in the virtual environment directory
`venv/lib/python3.VERSION/site-packages` and a few commands in `venv/bin`. Most
notably the `django-admin` command, but also commands called
`confusable_homoglyphs`, and `sqlformat`.

The `django-debug-toolbar` will be needed later for the `createsuperuser` and
`makemigrations` commands, so you might as well install it now.

The `docutils` package is needed for the admin documentation (found by clicking
the 'DOCUMENTATION' link in the top right corner of the admin pages
[https://signbank.ling.su.se/admin/]). If you forget to add it at the
installation phase, you can install it later, but then you'll have to restart
the Django server with `python bin/production.py runserver 0.0.0.0:8080` (it
automatically detects page changes, but installation of new modules does not
seem to be autodetected).


## <a id=d42>4. Configure Signbank</a> ##

The following files need to be edited:

``` sh
signbank/settings/base.py
signbank/settings/production.py
signbank/settings/settings_secret.py
```


### <a id=8cb>3.1. `signbank/settings/base.py`</a> ###

Here you’ll need to configure the timezone and default (UI?) language.

Modified settings in `signbank/settings/base.py`:

``` diff
 #: A string representing the time zone for this installation.
-TIME_ZONE = 'Europe/Helsinki'
+TIME_ZONE = 'Europe/Stockholm'

 #: A string representing the language code for this installation. This should be in standard language ID format.
 #: For example, U.S. English is "en-us".
-LANGUAGE_CODE = 'fi'
+LANGUAGE_CODE = 'en-us'

+# FIXME: change this? Or WSGI_FILE? (see https://finsl-signbank.readthedocs.io/en/latest/installation.html)
 # The full Python path of the WSGI application object that Django's built-in servers (e.g. runserver) will use.
 WSGI_APPLICATION = 'signbank.wsgi.application'
```


### <a id=128>3.2. `signbank/settings/production.py`</a> ###

Settings changed in `signbank/settings/production.py`:

``` diff
 #: IMPORTANT: The hostname that this signbank runs on, this prevents HTTP Host header attacks
-ALLOWED_HOSTS = ['signbank.csc.fi']
+ALLOWED_HOSTS = ['signbank.ling.su.se']
```

**Note:** [`ALLOWED_HOSTS` *may not contain a port number*.](Problems#b27)

``` diff
 # A list of directories where Django looks for translation files.
 LOCALE_PATHS = (
-    '/home/signbank/signbank-fi/locale',
+    '/home/stsbank/finsl-signbank/locale',
 )

 #: The absolute path to the directory where collectstatic will collect static files for deployment.
 #: Example: "/var/www/example.com/static/"
-STATIC_ROOT = '/var/www/signbank/static/'
+STATIC_ROOT = '/home/stsbank/finsl-signbank/signbank/static/'

 #: Absolute filesystem path to the directory that will hold user-uploaded files.
-MEDIA_ROOT = '/var/www/signbank/media/'
+MEDIA_ROOT = '/home/stsbank/finsl-signbank/media/'
```

`STATIC_ROOT` is a directory containing files checked out from signbank git
repo, while `MEDIA_ROOT` contain media files belonging to your own database
content (i.e. stuff you fill in yourself).


### <a id=2f5>3.3. `signbank/settings/settings_secret.py`</a> ###

Copy the `secret_settings.py` template:

``` sh
cd signbank/settings
cp -a settings_secret.py.template settings_secret.py
```

And modify the settings. To generate a new secret key use
https://miniwebtool.com/django-secret-key-generator/.

``` diff
 #: Make this unique, and don't share it with anybody. This is used to provide cryptographic signing.
-SECRET_KEY = 'INSERT_$$$$_YOUR_%%%%_SECRET_@@@@_KEY_%%%%%%_HERE'
+SECRET_KEY = '<SOMETHING ELSE>'

 #: A list of all the people who get code error notifications. When DEBUG=False and a view raises an exception,
 #: Django will email these people with the full exception information.
 ADMINS = (
-    ('Firstname Lastname', 'your.email@address.com'),
+    ('zrajm', 'sts-signbank@example.com')
 )

 DATABASES = {
     'default': {
         'ENGINE': 'django.db.backends.sqlite3',
-        'NAME': '/path/to/signbank.db',
+        'NAME': '/home/stsbank/finsl-signbank/signbank/dictionary/migrations/signbank.db',
     }
 }
```


## <a id=7e9>5. Setting Up the Database</a> ##

In this section we'll set up the database schema (using what Django calls
“**migrations**”) and populate **flatpages**.

First, **migrations**:

> Migrations are Django’s way of propagating changes you make to your models
> (adding a field, deleting a model, etc.) into your database schema. They’re
> designed to be mostly automatic, but you’ll need to know when to make
> migrations, when to run them, and the common problems you might run into.
> ([Django Documentation: Migrations])

These are the Django commands related to migrations (here we'll be using
`makemigration` and `migrate`):

> * `migrate`, which is responsible for applying and unapplying migrations.
> * `makemigrations`, which is responsible for creating new migrations based on the changes you have made to your models.
> * `sqlmigrate`, which displays the SQL statements for a migration.
> * `showmigrations`, which lists a project’s migrations and their status.

**Flatpages**, then. – Flatpages are simple HTML pages which are stored in the
database.

> A flatpage is an object with a URL, title and content. Use it for one-off,
> special-case pages, such as “About” or “Privacy Policy” pages, that you want
> to store in a database but for which you don’t want to develop a custom
> Django application.
>
> A flatpage can use a custom template or a default, systemwide flatpage
> template. It can be associated with one, or multiple, sites.
>
> The content field may optionally be left blank if you prefer to put your
> content in a custom template. ([Django Documentation: Flatpages])

Awright, let’s run the commands. (This procedure is also described in the
[FinSL-signbank: Database migration] docs).

``` sh
source venv/bin/activate
python bin/develop.py makemigrations
python bin/develop.py migrate
python bin/develop.py loaddata flatpages_initial_data
```

(When using an SQLite database the database file is still zero bytes in size
after running `makemigrations`, but the `migrate` command adds data to the
database, growing my database file from zero to about 700K in size.)

**Notes:**

* You'll might need to [fix faulty web page name in the database](Problems#a7b)
  if you're just created your database from scratch.
* At this point you might also want to do a [database restore](Database#73d) if
  you have an earlier database dump that you want to proceed from.

[Django Documentation: Migrations]: https://docs.djangoproject.com/en/4.2/topics/migrations/
[Django Documentation: Flatpages]: https://docs.djangoproject.com/en/4.2/ref/contrib/flatpages/
[FinSL-signbank: Database migration]: https://finsl-signbank.readthedocs.io/en/latest/installation.html#database-migration


## <a id=89a>7. Create Django Admin User</a> ##

You will need a Django admin user, which is created using Django subcommand
`createsuperuser`. You will be prompted for a username and password. If there’s
already a configured superuser the username prompt will include `(leave blank
to use 'USERNAME')`.

``` sh
source venv/bin/activate
python bin/develop.py createsuperuser
```

Congratulations! Your signbank is now installed, next you should: [Start your
Signbank](Running#e7e).


## <a id=2c0>Django Admin Pages (Static Files)</a> ##

Upon installing and loading the Django admin interface i noticed that
stylesheets etc weren't loaded. In the server config we had set up the
directory to be served statically as `finsl-signbank/signbank/static/` and the
CSS file the frontend was trying to load could be found in one of the
site-package directories created during the pip installation. In the end I did
the following to resolve the situation:

``` sh
cd finsl-signbank/signbank/static/
ln -s ../../venv/lib/python3.5/site-packages/django/contrib/*/static/* .
```

This symlinks from the static directory for the relevant packages (which were
only two, namely `gis` and `admin`). After this the admin pages loaded just
fine. [https://signbank.ling.su.se/admin/]


## <a id=f68>Django Admin Doc Pages (`docutils`)</a> ##

Clicking the ‘DOCUMENTATION’ link of the admin page gave me an error message
saying that the documentation requires the `docutils` package. So I installed
that using the following command:

``` sh
pip install docutils
```

And then killed and restarted Django with:

``` sh
python bin/production.py runserver 0.0.0.0:8080
```

<!--[eof]-->
