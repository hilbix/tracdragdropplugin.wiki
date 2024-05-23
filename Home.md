FYI: "Rename attachment" was added to this variant.

--------------------------

```
trac-admin my-trac initenv

git submodule add https://github.com/hilbix/tracdragdropplugin.git
( cd tracdragdropplugin && python3 setup.py bdist_egg )

ln -s --relative tracdragdropplugin/dist/*.egg my-trac/plugins/
```

in `my-trac/conf/trac.ini` add:

```
[components]
tracdragdrop.* = enabled
```
