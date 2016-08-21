# Issue 8 Proposals

## 1 Problem statement
**Attributes of base classes are not honoured**
If one creates two classes A & B, and B is subclassed from A, then attribute which are common in both B and A are always implemented as new attributes of B - rather than setting values on the base class. To be truely functional there needs to be a away to specify whether the attributes defined on B are redefinitions of the attributes, or whether they are attributes of the base class, and constraints should be honoured. Issue 3 is related here.

## 2 Analysis
In every class (whether subclassed or not), every instance attribute which is defined is implemented as a attribute or the class - whether or not an attribute of the same name has been declared on the parent class. 

Additionally the values for both the initial values and the constraints, are stored in the generated module in a `_constraints` dictionary as an instance attribute - and all other functionality is data driven.

Clearly the `_constraints` class attribute is redefined when class B is defined - and therefore the functionality which uses the `_constraints` attribute (default values and minima,maxima) will use the values defined for class B only - thereby overwriting any other constraints defined for class A.

## 3 Solutions

We have three possible solutions : 

1. In no case should we ever initialise the base class - i.e. remove the super call from the fabricated `__init__` method on all classes. Essentially every redefined attribute always hides it's counterpart on the parent - this includes any defined constraints. This would not provide the expected behaviour and is rejected.
1. Initialise the base class correctly in all cases - always pass in 'spare' keyword and positional arguments, and explicitly set all attributes to the initial values defined for the sub-class. Will also need to change how constraints are defined as the parent class constraints will still be used in all cases (since the parent `__init__` will be called last and overwrite everything set in the sub_class `__init__`). We can solve this by storing constraints at a class, and not a instance level.
1. Initialise the base class first - including any re-defined attributes, and then set up remaining attributes on the sub class - including constraints if defined. Will still need to rework constraints - as now constraints on the parent class will always be ignored - even if none are defined on the sub class. Again we can can resolve this by storing constraints at a class, and not a instance level.
1. Remove the `_constraints` dictionary entirely, and make the defaults and constraints ranges effectively hardcoded. With this change, and ensuring super is called consistently will ensure that the inheritance works in all expected cases - that defaults in the base class are used only if none are defined in the parent; that constraints stack correctly (e.g. the parent class can limit values to -1.0 to +1.0, and a base class can attempt to define the limits as 1 to 2 - in this case the parent class limits will be applied correctly as expected).

Note : The generated code is currently inconsistent when calling super (i.e. using the inheritance mechanism). The sub-class `__init__` method always calls super for the parent class `__init__` regardless of whether there are any arguments to be passed. It is always always called last in the sub-class `__init__` - this is the proximate cause of Issue #8. On the other hand when setting attributes super is never called under any circumstances - i.e. all define attributes hide the parameters on the base class. There is a question if this is good or not.

It is suggested therefore that solution 4 is used. The constraints code will be reworked so that constraints are effectively 'hard coded'. 