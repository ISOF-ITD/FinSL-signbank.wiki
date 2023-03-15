# <a id=666>Translations</a> #


## <a id=c85>Adding a New Language</a> ##

The file `docs/translation.rst` contains some interesting docs.

Add relevant language to `LANGUAGES` is `base.py` config file.

Run:

``` sh
python bin/develop.py makemigrations
python bin/develop.py migrate
```

The page should now load again, and have the extra language button enabled.

This will have to be performed separately for the production environment:

``` sh
python bin/production.py makemigrations
python bin/production.py migrate
```

Works! Yay!


## <a id=906>Updating Translations</a> ##

Throughout the source code there are annotations specifying which text in the
source that is translatable. These can (automatically) assembled into a `.po`
file containing these messages, into which one may write translations. These
translations are thereafter compiled into something which the Django
application uses (a corresponding .mo file, if I understand correctly).

``` sh
locale/sv/LC_MESSAGES/django.po
```


### <a id=28d>Creating a New `.po` File</a> ###

To prepare or update `.po` file with all the messages currently existing in the
source code, run the following command (`-i venv` option ignores the python
virtual environment folder, and does not traverse code found there).

``` sh
source venv/bin/activate
python bin/develop.py makemessages -i venv
```


### <a id=272>Writing Translations</a> ###

After having updated the `.po` file, the new messages can be compiled using the
following command (the `--locale sv` option is optional, if not used then
*everything* is recompiled, and that just takes a bit longer).

``` sh
python bin/develop.py compilemessages --locale sv
```

**Note:** [How to fix the 'Can't find msgfmt' failure.](Problems#d4f)

<!--[eof]-->
