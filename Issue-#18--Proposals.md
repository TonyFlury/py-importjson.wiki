# Issue 18 Proposals

## 1 Problem statement
**Strange constraints behaviour**
Constraints defined on inherited classes exhibit some very strange behavior - in that only constraints defined by the super class are honored - and any further constraints defined by the child class are ignored.

Constraints are only honoured as defined by the child class when there are no constraints defined by the super class.


## 2 Analysis
The limits etc applied as constraints are recorded on each instant as a dictionary - and due to the order in which the instances are initialised, the constraints on the parent class always over write any defined on the sub class - even if the parent class does not define any constraints at all.

## 3 Solutions

We have three possible solutions : 

1. In no case should we ever initialise the base class - i.e. remove the super call from the fabricated `__init__` method on all classes. Essentially every redefined attribute always hides it's counterpart on the parent - this includes any defined constraints. This would not provide the expected behaviour and is rejected.
1. Initialise the base class first - including any re-defined attributes, and then set up remaining attributes on the sub class - including constraints if defined. Constraints on the parent class will always be ignored - even if none are defined on the sub class. This is would be unexpected behaviour and is rejected.
1. Store constraints at a class, and not a instance level - similar to solution 4.
1. Use a instance variable with a different name in each class, and therefore the base class will never override the constraints defined on the base class - similar to solution 3.
1. Remove the `_constraints` dictionary entirely, and make the defaults and constraints ranges effectively hardcoded. With this change, and ensuring super is called consistently will ensure that the inheritance works in all expected cases - that defaults in the base class are used only if none are defined in the parent; that constraints stack correctly (e.g. the parent class can limit values to -1.0 to +1.0, and a base class can attempt to define the limits as 1 to 2 - in this case the parent class limits will be applied correctly as expected).

It is suggested therefore that solution 5 is used. The constraints code will be reworked so that constraints are effectively 'hard coded'. 