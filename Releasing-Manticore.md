To release manticore

1. Merge a PR bumping the version number in setup.py, and updating the changelog with the version being released
2. Tag that commit with the version number, and push tags
3. Push to pypi
    - `python setup.py sdist`
    - `twine upload dist/*`


## Resources

- https://packaging.python.org/tutorials/distributing-packages/
- http://python-packaging.readthedocs.io/en/latest/index.html
- http://python-packaging.readthedocs.io/en/latest/minimal.html#publishing-on-pypi