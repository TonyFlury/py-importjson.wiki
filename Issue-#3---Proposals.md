# Issue 3 Proposals

## 1 Problem statement
**Attributes of base classes are not honoured**
If one creates two classes A & B, and B is subclassed from A, then attribute which are common in both B and A are always implemented as new attributes of B - rather than setting values on the base class. To be truely functional there needs to be a away to specify whether the attributes defined on B are redefinitions of the attributes, or whether they are attributes of the base class. 

This is related to Issue #8.

## 2 Analysis
Current in every class (whether subclassed or not), every instance attribute which is defined is implemented as a attribute or that class - whether or not an attribute of the same name has been declared on the parent class. Therefore - it is only possible to have two behaviours : 

1. Don't redefine the attribute: Instances of the Subclass will have the default values for the attributes as defined in the parent class, unless the attributes are explicitly passed in when the instance is created.
1. Redefine the attribute : Instances of the Subclass will have whatever default values are defined in the subclass, Issue #8 prevents this from happening.

The 1st behaviour is correct for the case where the attributes are not redefined in the base class, but the 2nd behaviour is almost certainly broken from a user perspective as any defaults on the sub class are effectively ignored. In this case the user might expect the new Instance attribute to hide the attribute from the Base class, and all the sub-class defined defaults and constraints to be applied - if Issue #8 is fixed.

There is a missing 3rd behaviour which we might expect to be able to generate, but which is impossible with the current code. We might want to be able to redefine an attribute, so as to change the initial value of the base attribute but not hide it (i.e. not redefine constraints etc).

## 3 Solutions

We have 3 behaviours, of which 1 is implemented correctly, one is implemented but broken, and one is not possible at all.

Looking at case 3 first - where we might wish to define a starting value for a base attribute, but not hide the attribute already defined in the base class:
We are only able to subclass from a class defined in the JSON - and therefore we know that there is no functionality based on the setting of an attribute, aside that is from actually setting the value. To the user then it doesn't matter where the attribute is set (either on the base class or the subclass), so long as the value is expected. At this stage then it is not relevant to try to suppress the sub-classes attribute definition, but it is neccessary to ensure that initialising the base class does not overwrite any attribute already set by the sub-class - i.e. in the simple case it becomes the same as issue 2.

Note : If we get to the point where it is possible to subclass from an arbritary class, then It can be imagined that setting an attribute to a specific value during the instance creation phase, may trigger some side effects from the base class which are important as to how the functionality of the class operates in future. In this case then we might need to revisit this case.

Looking at case 2:
We have three possible solutions : 

1. In no case should we ever initialise the base class - i.e. remove the super call from the fabricated `__init__` method on all classes. Essentially every redefined attribute always hides it's counterpart on the parent - this includes any defined constraints. This would not provide the expected behaviour and is rejected.
1. Initialise the base class correctly in all cases - always pass in 'spare' keyword and positional arguments, and explicitly set all attributes to the initial values defined for the sub-class. Will also need to change how constraints are defined as the parent class constraints will still be used in all cases (since the parent `__init__` will be called last and overwrite everything set in the sub_class `__init__`) - see also issue #8.
1. Initialise the base class first - including any re-defined attributes, and then set up remaining attributes on the sub class - including constraints if defined. Will still need to rework constraints - as now constraints on the parent class will always be ignored - even if none are defined on the sub class.

Note : The generated code is currently inconsistent when calling super (i.e. using the inheritance mechanism). The sub-class `__init__` method always calls super for the parent class `__init__` regardless of whether there are any arguments to be passed. It is always always called last in the sub-class `__init__` - this is the proximate cause of Issue #8. On the other hand when setting attributes super is never called under any circumstances - i.e. all define attributes hide the parameters on the base class. There is a question if this is good or not.

Since we know that any parent class defined in the JSON has no side effects, there is no harm either way in the order.
It is suggested therefore that solution 3 is used. The constraints code will be reworked so that if the attr exists on the base class then the base_class constraint is used - either by using super to execute the super class constraint check (either before or after the sub-class check), or by explicitly using super to set the attribute on the parent class. Will also need to ensure that sub-class constraints don't overwrite super class constraints - but add to them.

The same analysis applies to Issue #8 as they stem from the same problem : We either fail to initialise the parent class correctly, or in the wrong order or both, and we don't take into account data such as the constraints being modified by both.