# <a id=db2>Other Stuff</a> #


## <a id=fcc>Static Files in Django</a> ##

On how Django handles static files see [this Stack Overflow answer](https://stackoverflow.com/a/48776397/351162).

``` console
$ python bin/production.py collectstatic

You have requested to collect static files at the destination
location as specified in your settings:

    /home/stsbank/sts-signbank/signbank/static

This will overwrite existing files!
Are you sure you want to do this?

Type 'yes' to continue, or 'no' to cancel: yes

231 static files copied to '/home/stsbank/sts-signbank/signbank/static'.
```

<!--[eof]-->
