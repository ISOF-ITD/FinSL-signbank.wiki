# <a id=e7e>Running Signbank</a> #

This chapter assumes you have Signbank up and running. If not consult [the
installation chapter](Install#e8c) first.


## <a id=378>Start Locally (Development)</a> ##

If everything is configured correctly, you can start a local instance with
following commands:

``` sh
source venv/bin/activate
python bin/develop.py runserver localhost:8000
```

Or, using the flag `--insecure`, which allows static files to be transferred
using http://, rather than the https:// protocol.

``` sh
source venv/bin/activate
python bin/develop.py runserver --insecure
```

And then access your Signbank through: [`http://localhost:8000/`](http://localhost:8000/). – This is
fine for development, or testing that you’ve managed to set everything up
correctly (or at least well enough for it to run). If your plan is to set up a
production version of FinSL-signbank server then continue reading.

(If you get the error `ModuleNotFoundError: No module named 'debug_toolbar'`
when trying to start, run the command, `pip install django-debug-toolbar`. See
this [Stack Overflow answer](https://stackoverflow.com/a/54514011/351162).)

**Note:** [Fix `unapplied migration(s)` warning on startup.](Problems#b72)


## <a id=103>Start on Server (Production Environment)</a> ##

The server is setup so that our Django web server talks to port 8080, but
externally we access it by going to `https://signbank.ling.su.se/`. (There’s
some additional server setup which I wasn’t responsible for, which moves web
traffic between the two.)

Or run in your network/internet by entering your IPaddress or your hostname
(you can change the port if needed).

``` sh
source venv/bin/activate
python bin/production.py runserver 0.0.0.0:8080
```

[https://finsl-signbank.readthedocs.io/en/latest/installation.html#database-migration]

**Note:** [Fix `unapplied migration(s)` warning on startup.](Problems#b72)


<!--[eof]-->
