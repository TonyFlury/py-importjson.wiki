# importjson

The importjson project is a python module which allows a developer to use a simple JSON data definition as a factory for the creation of data and classes, simply by importing the JSON file. 

## 1 Summary of functionality.

* Creates a module when JSON file is imported.
* Classes defined within the module.
* Can define Module, class and Instance attributes which are created correctly.
* Can constraint type, minimum, maximum of instance attributes.
* Can define one class to be sub-classed from another in the same JSON.
* Can extend constraints further by sub-classing class from JSON file and extending special methods

## 2 Advantages

Reduces the need for the developer to write boilerplate code to load/validate the json file, and then extract usable data from the json in a easily reusable way.

## 3 Availability

* Documentation (on readthedocs.org) : [http://py-importjson.readthedocs.org/en/latest/]
* Installable Package (on pypi) : [https://pypi.python.org/pypi/importjson](https://pypi.python.org/pypi/importjson)
* Source Code (on github) : [https://github.com/TonyFlury/py-importjson](https://github.com/TonyFlury/py-importjson)

## 4 Status

Current version is 0.0.1a6 
This version is Alpha code. It has been unit-tested (unit-test script included in the github source) with 99% coverage (one line not exercised).

## 5 Getting Involved

If you want to be involved - please email [Tony Flury](mailto: anthony.flury@btinternet.com). There are various ways that you can be involved - Code development, beta-testers, documentation.

If you join the team - please make sure you read [Developers Guide](https://github.com/TonyFlury/py-importjson/wiki/Developers-Guide)

## 6 Known Issues/Shortcomings

* Can't define tuple data for any attribute in the JSON
* Can't constrain attribute to be any type other than a few known builtins, or types defined in the same JSON.
* When sub=classing - can't define attributes which are actually initialization values on base-class. Base class is only initialised by any "excess" positional and keyword arguments which are passed when instances are defined - which defeats some of the power of subclassing.
* Can't define documentation strings for instance attributes.
  
## 7 Future extensions
* Enable attributes to be read only
* Enable attributes to be constrained to Not None
* Extend sub-classing functionality - to allow JSON to define base-class attributes.
* Extend constraints to allow types to be any custom class.
* Simple JSON syntax to define factory for classes instances - maybe with "nameable" instances