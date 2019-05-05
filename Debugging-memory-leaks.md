Valgrind can be used to debug memory leaks.

You'll need to download the [Python valgrind suppressions file](https://raw.githubusercontent.com/python/cpython/3.6/Misc/valgrind-python.supp), read the [documentation](https://github.com/python/cpython/blob/master/Misc/README.valgrind) for using this, tl;dr uncomment the *Free, *Realloc suppressions in the file.

Install `python3-dbg` to get `python3dm` for which you'll need to recompile the program and any native libs with (e.g. numpy)

```bash
$ valgrind --suppressions=valgrind-python.supp python3dm -m flowty ...
```

Or for tests


```bash
$ valgrind --suppressions=valgrind-python.supp python3dm -m pytest
```

If you don't use `python3-dbg` you'll end up with a huge number of false positives thrown by the python interpreter.