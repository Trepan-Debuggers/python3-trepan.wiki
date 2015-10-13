Using easy_install
-------------------

If you are using pythonenv or don't need special root access to install:

```console
   $ pip trepan3k
```

If you need root access you may insert `sudo` in front or become root

```console
$ sudo pip trepan3k
```

or
```console
   $ su root
   # pip install trepan3k
```


From source
-----------

```console
    $ git clone https://code.google.com/p/python3-trepan
    $ cd python-trepan3k
    $ make check-short # to run tests
    $ make install # if pythonbrew or you don't need root access
    $ sudo make install # if pythonbrew or you do need root access
```

Above I used GNU "make" to run and install. However this just calls `python setup.py` to do the right thing. So if you are more familiar with `setup.py` you can use that directly. For example:

```console
    $ ./setup.py test
    $ ./setup.py install
```
