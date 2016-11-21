Notes
-----

+ Started from project discussed in: 

  + https://stormpath.com/blog/building-simple-cli-interfaces-in-python

+ Install dependencies using:

```
>>>> pip install -e .[test]
```

+ Run all tests:

```
>>>> python setup.py test
```

+ Deploy to PyPI with:

```
>>>> python setup.py sdist bdist_wheel
>>>> twine upload dist/* --skip-existing
```