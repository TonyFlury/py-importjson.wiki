# Issue #10 Proposals

For details of the enhancement - see [Issue 10](https://github.com/TonyFlury/py-importjson/issues/10) in the issues log.

## Proposed JSON format

A suggested json format/syntax is proposed in the Issue 10 record. This proposals records the pros and cons of the suggestion

**Pros:** 
* JSON is clear
* Follows existing naming mechanisms for `special` sections: ``__class__attributes__``, ``__doc__``, ``__constraints__`` etc
**Cons:**
* Yet another "special section", - lots of underscores which are normally used for hidden/private values in python

## Alternative Proposal

An alternative suggestion to start using a "dotted name" system for special sections:
* .class_attributes (instead of ``__class__attributes__``)
* .doc (instead of ``__doc__``)
* .constraints (instead of ``__constraints__``)
* .factory (instead of the proposed ``__factory__``)

**Pros**
* JSON is cleaner - less ``__`` noise
* A bit more like python in terms of declarations
* might allow local and globals dotted notation - see below

**Cons **
* Would need to think about existing functionality - do we accept both formats - or make the ``__`` formats obsolete for a few releases

## Global & local notation

Using a dotted notation would pave the way for an implementation of global/local names. for instance in a JSON file which defined a "colour" class : 
* Inside the "colour" dictionary - a name of ``.class_attributes`` would define the class attributes for the colour class.
* Outside the colour dictionary (i.e. directly under the top level dictionary) the JSON could define a ``colour.class_attributes`` would similarly define the class attributes for the colour class
