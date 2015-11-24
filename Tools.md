# Tools to be used when editing/testing 

## Unit testing
All Unit tests are implemented in test/test_importjson.py using the unittest package
    
    python test/test_importjson.py

## Coverage testing

    coverage run --source importjson/importjson.py test/test_importjson.py
    coverage html
    xdg-open htmlcov/index.html 

Within the browswer window check specifically for missed lines

## Documentation
To test that your README.rst edits are correct 

    restview --strict README.rst

Check the formatting in the browser window/tab

## Build
### Building a source package

    python setup.py sdist.

The sdist should be added to GITHUB

### Building a python wheel

    python setup.py bdist_wheel

### Uploading to pypi

    twine upload dist/importjson-<version>-<info>.whl

Info is currently "py2-none-any" - but that might change for future release - for instance if testing is completed against other python versions.