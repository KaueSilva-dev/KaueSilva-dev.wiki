## Table of Content

- [Introduction](#introduction)
- [Code Smells](#code-smells)
  + [Long Method](#long-method)
  + [Large Class](#large-class)
  + [Primitive Obsession](#primitive-obsession)
  + [Long Parameter List](#long-parameter-list)
  + [Switch Statements](#switch-statements)
  + [Temporary Field](#temporary-field)
  + [Divergent Change](#divergent-change)
  + [Shotgun Surgery](#shotgun-surgery)
  + [Comments](#comments)
  + [Duplicate Code](#duplicate-code)
  + [Lazy Class](#lazy-class)
  + [Data Class](#data-class)
  + [Dead Code](#dead-code)
  + [Speculative Generality](#speculative-generality)
  + [Feature Envy](#feature-envy)
  + [Message Chains](#message-chains)
- [Refactoring](#refactoring)
  + [Extract Method](#extract-method)
  + [Inline Method](#inline-method)
  + [Extract Variable](#extract-variable)
  + [Inline Temp](#inline-temp)
  + [Replace Temp with Query](#replace-temp-with-query)
  + [Split Temporary Variable](#split-temporary-variable)
  + [Remove Assignments to Parameters](#remove-assignments-to-parameters)
  + [Replace Method with Method Object](#replace-method-with-method-object)
  + [Substitute Algorithm](#substitute-algorithm)
  + [Move Method](#move-method)
  + [Move Field](#move-field)
  + [Extract Class](#extract-class)
  + [Inline Class](#inline-class)
  + [Introduce Foreign Method](#introduce-foreign-method)
  + [Introduce Local Extension](#introduce-local-extension)
  + [Replace Array with Object](#replace-array-with-object)
  + [Duplicate Observed Data](#duplicate-observed-data)
  + [Replace Magic Number with Symbolic Constant](#replace-magic-number-with-symbolic-constant)
  + [Replace Type Code with Class](#replace-type-code-with-class)
  + [Replace Type Code with Subclasses](#replace-type-code-with-subclasses)
  + [Decompose Conditional](#decompose-conditional)
  + [Consolidate Conditional Expression](#consolidate-conditional-expression)
  + [Consolidate Duplicate Conditional Fragments](#consolidate-duplicate-conditional-fragments)
  + [Remove Control Flag](#remove-control-flag)
  + [Replace Nested Conditional with Guard Clauses](#replace-nested-conditional-with-guard-clauses)
  + [Replace Conditional with Polymorphism](#replace-conditional-with-polymorphism)
  + [Introduce Null Object](#introduce-null-object)
  + [Rename Method](#rename-method)
  + [Add Parameter](#add-parameter)
  + [Remove Parameter](#remove-parameter)
  + [Separate Query from Modifier](#separate-query-from-modifier)
  + [Parameterize Method](#parameterize-method)
  + [Replace Parameter with Explicit Methods](#replace-parameter-with-explicit-methods)
  + [Preserve Whole Object](#preserve-whole-object)
  + [Replace Parameter with Method Call](#replace-parameter-with-method-call)
  + [Introduce Parameter Object](#introduce-parameter-object)
  + [Replace Constructor with Factory Method](#replace-constructor-with-factory-method)
  + [Replace Error Code with Exception](#replace-error-code-with-exception)
  + [Replace Exception with Test](#replace-exception-with-test)
- [Further Reading](#further-reading)

## Introduction

The purpose of this guide is to demonstrate with examples how to identify code
smells and refactor existing source code. After reading this guide you'll be
able to use a few techniques to refactor code, decrease cognitive complexity,
increase readability, write better code and prepared for tests.

For this section will be used a lot of examples from the
[Refactoring.guru](https://refactoring.guru/) please check the site for more
detailed information and examples.

## Code Smells

### Long Method

#### Signs and Symptoms

A method contains too many lines of code. Generally, any method longer than ten
lines should make you start asking questions.

![https://refactoring.guru/images/refactoring/content/smells/long-method-01.png](https://refactoring.guru/images/refactoring/content/smells/long-method-01.png)

#### Reasons for the Problem

Like the Hotel California, something is always being added to a method but
nothing is ever taken out. Since it's easier to write code than to read it, this
"smell" remains unnoticed until the method turns into an ugly, oversized beast.

Mentally, it's often harder to create a new method than to add to an existing
one: "But it's just two lines, there's no use in creating a whole method just
for that..." Which means that another line is added and then yet another,
giving birth to a tangle of spaghetti code.

#### Treatment

As a rule of thumb, if you feel the need to comment on something inside a
method, you should take this code and put it in a new method. Even a single line
can and should be split off into a separate method, if it requires explanations.
And if the method has a descriptive name, nobody will need to look at the code
to see what it does.

- To reduce the length of a method body, use [Extract Method](#extract-method).

- If local variables and parameters interfere with extracting a method, use
[Replace Temp with Query](#replace-temp-with-query), 
[Introduce Parameter Object](#introduce-parameter-object) or
[Preserve Whole Object](#preserve-whole-object).

- If none of the previous recipes help, try moving the entire method to a
separate object via
[Replace Method with Method Object](#replace-method-with-method-object).

- Conditional operators and loops are a good clue that code can be moved to a
separate method. For conditionals, use
[Decompose Conditional](#decompose-conditional). If loops are in the way, try
[Extract Method](#extract-method).

#### Payoff

- Among all types of object-oriented code, classes with short methods live
longest. The longer a method or function is, the harder it becomes to understand
and maintain it.

- In addition, long methods offer the perfect hiding place for unwanted
duplicate code.

#### Performance

Does an increase in the number of methods hurt performance, as many people
claim? In almost all cases the impact is so negligible that it's not even worth
worrying about.

Plus, now that you have clear and understandable code, you're more likely to
find truly effective methods for restructuring code and getting real performance
gains if the need ever arises.

### Large Class

#### Signs and Symptoms

A class contains many fields/methods/lines of code.

![https://refactoring.guru/images/refactoring/content/smells/large-class-01.png](https://refactoring.guru/images/refactoring/content/smells/large-class-01.png)

#### Reasons for the Problem

Classes usually start small. But over time, they get bloated as the program
grows.

As is the case with long methods as well, programmers usually find it mentally
less taxing to place a new feature in an existing class than to create a new
class for the feature.

#### Treatment

When a class is wearing too many (functional) hats, think about splitting it up:

- [Extract Class](#extract-class) helps if part of the behavior of the large
class can be spun off into a separate component.

- [Extract Subclass <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/extract-subclass)
helps if part of the behavior of the large class can be implemented in different
ways or is used in rare cases.

- [Extract Interface <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/extract-interface)
helps if it's necessary to have a list of the operations and behaviors that the
client can use.

- If a large class is responsible for the graphical interface, you may try to
move some of its data and behavior to a separate domain object. In doing so, it
may be necessary to store copies of some data in two places and keep the data
consistent. [Duplicate Observed Data](#duplicate-observed-data) offers a way to
do this.

#### Payoff

- Refactoring of these classes spares developers from needing to remember a
large number of attributes for a class.

- In many cases, splitting large classes into parts avoids duplication of code
and functionality.

### Primitive Obsession

#### Signs and Symptoms

- Use of primitives instead of small objects for simple tasks (such as currency,
ranges, special strings for phone numbers, etc.)

- Use of constants for coding information (such as a constant
`USER_ADMIN_ROLE = 1` for referring to users with administrator rights.)

- Use of string constants as field names for use in data arrays.

![https://refactoring.guru/images/refactoring/content/smells/primitive-obsession-01.png](https://refactoring.guru/images/refactoring/content/smells/primitive-obsession-01.png)

#### Reasons for the Problem

Like most other smells, primitive obsessions are born in moments of weakness.
"Just a field for storing some data!" the programmer said. Creating a primitive
field is so much easier than making a whole new class, right? And so it was
done. Then another field was needed and added in the same way. Lo and behold,
the class became huge and unwieldy.

Primitives are often used to "simulate" types. So instead of a separate data
type, you have a set of numbers or strings that form the list of allowable
values for some entity. Easy-to-understand names are then given to these
specific numbers and strings via constants, which is why they're spread wide and
far.

Another example of poor primitive use is field simulation. The class contains a
large array of diverse data and string constants (which are specified in the
class) are used as array indices for getting this data.

#### Treatment

- If you have a large variety of primitive fields, it may be possible to
logically group some of them into their own class. Even better, move the
behavior associated with this data into the class too. For this task, try
[Replace Data Value with Object <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/replace-data-value-with-object).

- If the values of primitive fields are used in method parameters, go with
[Introduce Parameter Object](#introduce-parameter-object) or
[Preserve Whole Object](#preserve-whole-object).

- When complicated data is coded in variables, use
[Replace Type Code with Class](#replace-type-code-with-class),
[Replace Type Code with Subclasses](#replace-type-code-with-subclasses) or
[Replace Type Code with State/Strategy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/replace-type-code-with-state-strategy).

- If there are arrays among the variables, use
[Replace Array with Object](#replace-array-with-object).

#### Payoff

- Code becomes more flexible thanks to use of objects instead of primitives.

- Better understandability and organization of code. Operations on particular
data are in the same place, instead of being scattered. No more guessing about
the reason for all these strange constants and why they're in an array.

- Easier finding of duplicate code.

### Long Parameter List

#### Signs and Symptoms

More than three or four parameters for a method.

![https://refactoring.guru/images/refactoring/content/smells/long-parameter-list-01.png](https://refactoring.guru/images/refactoring/content/smells/long-parameter-list-01.png)

#### Reasons for the Problem

A long list of parameters might happen after several types of algorithms are
merged in a single method. A long list may have been created to control which
algorithm will be run and how.

Long parameter lists may also be the byproduct of efforts to make classes more
independent of each other. For example, the code for creating specific objects
needed in a method was moved from the method to the code for calling the method,
but the created objects are passed to the method as parameters. Thus the
original class no longer knows about the relationships between objects, and
dependency has decreased. But if several of these objects are created, each of
them will require its own parameter, which means a longer parameter list.

It's hard to understand such lists, which become contradictory and hard to use
as they grow longer. Instead of a long list of parameters, a method can use the
data of its own object. If the current object doesn't contain all necessary
data, another object (which will get the necessary data) can be passed as a
method parameter.

#### Treatment

- Check what values are passed to parameters. If some of the arguments are just
results of method calls of another object, use
[Replace Parameter with Method Call](#replace-parameter-with-method-call).
This object can be placed in the field of its own class or passed as a method
parameter.

- Instead of passing a group of data received from another object as parameters,
pass the object itself to the method, by using
[Preserve Whole Object](#preserve-whole-object).

- If there are several unrelated data elements, sometimes you can merge them
into a single parameter object via
[Introduce Parameter Object](#introduce-parameter-object).

#### Payoff

- More readable, shorter code.

- Refactoring may reveal previously unnoticed duplicate code.

#### When to Ignore

Don't get rid of parameters if doing so would cause unwanted dependency between
classes.

### Switch Statements

#### Signs and Symptoms

You have a complex `switch` operator or sequence of `if` statements.

![https://refactoring.guru/images/refactoring/content/smells/switch-statements-01.png](https://refactoring.guru/images/refactoring/content/smells/switch-statements-01.png)

#### Reasons for the Problem

Relatively rare use of `switch` and `case` operators is one of the hallmarks of
object-oriented code. Often code for a single `switch` can be scattered in
different places in the program. When a new condition is added, you have to find
all the `switch` code and modify it.

As a rule of thumb, when you see `switch` you should think of polymorphism.

#### Treatment

- To isolate `switch` and put it in the right class, you may need
[Extract Method](#extract-method) and then [Move Method](#move-method).

- If a `switch` is based on type code, such as when the program's runtime mode
is switched, use
[Replace Type Code with Subclasses](#replace-type-code-with-subclasses)
or
[Replace Type Code with State/Strategy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/replace-type-code-with-state-strategy).

- After specifying the inheritance structure, use
[Replace Conditional with Polymorphism <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/replace-conditional-with-polymorphism).

- If there aren't too many conditions in the operator and they all call same
method with different parameters, polymorphism will be superfluous. If this
case, you can break that method into multiple smaller methods with
[Replace Parameter with Explicit Methods](#replace-parameter-with-explicit-methods)
and change the `switch` accordingly.

- If one of the conditional options is `null`, use
[Introduce Null Object](#introduce-null-object).

#### Payoff

Improved code organization.

#### When to Ignore

- When a `switch` operator performs simple actions, there's no reason to make
code changes.

- Often switch operators are used by factory design patterns (
[Factory Method <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/design-patterns/factory-method)
or [Abstract Factory <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/design-patterns/abstract-factory)
) to select a created class.

### Temporary Field

#### Signs and Symptoms

Temporary fields get their values (and thus are needed by objects) only under
certain circumstances. Outside of these circumstances, they're empty.

![https://refactoring.guru/images/refactoring/content/smells/temporary-field-01.png](https://refactoring.guru/images/refactoring/content/smells/temporary-field-01.png)

#### Reasons for the Problem

Oftentimes, temporary fields are created for use in an algorithm that requires a
large amount of inputs. So instead of creating a large number of parameters in
the method, the programmer decides to create fields for this data in the class.
These fields are used only in the algorithm and go unused the rest of the time.

This kind of code is tough to understand. You expect to see data in object
fields but for some reason they're almost always empty.

#### Treatment

- Temporary fields and all code operating on them can be put in a separate class
via [Extract Class](#extract-class). In other words, you're creating a method
object, achieving the same result as if you would perform
[Replace Method with Method Object](#replace-method-with-method-object).

- [Introduce Null Object](#introduce-null-object) and integrate it in place of
the conditional code which was used to check the temporary field values for
existence.

#### Payoff

Better code clarity and organization.

### Divergent Change

> *Divergent Change* resembles [Shotgun Surgery](#shotgun-surgery) but is
> actually the opposite smell. *Divergent Change* is when many changes are made
> to a single class. *Shotgun Surgery* refers to when a single change is made to
> multiple classes simultaneously.

#### Signs and Symptoms

You find yourself having to change many unrelated methods when you make changes
to a class. For example, when adding a new product type you have to change the
methods for finding, displaying, and ordering products.

![https://refactoring.guru/images/refactoring/content/smells/divergent-change-01.png](https://refactoring.guru/images/refactoring/content/smells/divergent-change-01.png)

#### Reasons for the Problem

Often these divergent modifications are due to poor program structure or
"copypasta programming".

#### Treatment

- Split up the behavior of the class via [Extract Class](#extract-class).

- If different classes have the same behavior, you may want to combine the
classes through inheritance (
[Extract Superclass <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/extract-superclass)
and [Extract Subclass <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/extract-subclass)).

#### Payoff

- Improves code organization.

- Reduces code duplication.

- Simplifies support.

### Shotgun Surgery

> *Shotgun Surgery* resembles [Divergent Change](#divergent-change) but is
> actually the opposite smell. *Divergent Change* is when many changes are made
> to a single class. *Shotgun Surgery* refers to when a single change is made to
> multiple classes simultaneously.

#### Signs and Symptoms

Making any modifications requires that you make many small changes to many
different classes.

![https://refactoring.guru/images/refactoring/content/smells/shotgun-surgery-01.png](https://refactoring.guru/images/refactoring/content/smells/shotgun-surgery-01.png)

#### Reasons for the Problem

A single responsibility has been split up among a large number of classes. This
can happen after overzealous application of
[Divergent Change](#divergent-change).

#### Treatment

- Use [Move Method](#move-method) and [Move Field](#move-field) to move existing
class behaviors into a single class. If there's no class appropriate for this,
create a new one.

- If moving code to the same class leaves the original classes almost empty, try
to get rid of these now-redundant classes via [Inline Class](#inline-class).

#### Payoff

- Better organization.

- Less code duplication.

- Easier maintenance.

### Comments

#### Signs and Symptoms

A method is filled with explanatory comments.

![https://refactoring.guru/images/refactoring/content/smells/comments-01.png](https://refactoring.guru/images/refactoring/content/smells/comments-01.png)

#### Reasons for the Problem

Comments are usually created with the best of intentions, when the author
realizes that his or her code isn't intuitive or obvious. In such cases,
comments are like a deodorant masking the smell of fishy code that could be
improved.

> The best comment is a good name for a method or class.

If you feel that a code fragment can't be understood without comments, try to
change the code structure in a way that makes comments unnecessary.

#### Treatment

- If a comment is intended to explain a complex expression, the expression
should be split into understandable subexpressions using
[Extract Variable](#extract-variable).

- If a comment explains a section of code, this section can be turned into a
separate method via [Extract Method](#extract-method). The name of the new
method can be taken from the comment text itself, most likely.

- If a method has already been extracted, but comments are still necessary to
explain what the method does, give the method a self-explanatory name. Use
[Rename Method](#rename-method) for this.

- If you need to assert rules about a state that's necessary for the system to
work, use
[Introduce Assertion <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/introduce-assertion).

#### Payoff

Code becomes more intuitive and obvious.

#### When to Ignore

Comments can sometimes be useful:

- When explaining **why** something is being implemented in a particular way.

- When explaining complex algorithms (when all other methods for simplifying the
algorithm have been tried and come up short).

### Duplicate Code

#### Signs and Symptoms

Two code fragments look almost identical.

![https://refactoring.guru/images/refactoring/content/smells/duplicate-code-01.png](https://refactoring.guru/images/refactoring/content/smells/duplicate-code-01.png)

#### Reasons for the Problem

Duplication usually occurs when multiple programmers are working on different
parts of the same program at the same time. Since they're working on different
tasks, they may be unaware their colleague has already written similar code that
could be repurposed for their own needs.

There's also more subtle duplication, when specific parts of code look different
but actually perform the same job. This kind of duplication can be hard to find
and fix.

Sometimes duplication is purposeful. When rushing to meet deadlines and the
existing code is "almost right" for the job, novice programmers may not be able
to resist the temptation of copying and pasting the relevant code. And in some
cases, the programmer is simply too lazy to de-clutter.

#### Treatment

- If the same code is found in two or more methods in the same class: use
[Extract Method](#extract-method) and place calls for the new method in both
places.

- If the same code is found in two subclasses of the same level:

  + Use [Extract Method](#extract-method) for both classes, followed by
  [Pull Up Field <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/pull-up-field)
  for the fields used in the method that you're pulling up.

  + If the duplicate code is inside a constructor, use
  [Pull Up Constructor Body <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/pull-up-constructor-body).

  + If the duplicate code is similar but not completely identical, use
  [Form Template Method <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/form-template-method).

  + If two methods do the same thing but use different algorithms, select the
  best algorithm and apply [Substitute Algorithm](#substitute-algorithm).

- If duplicate code is found in two different classes:

  + If the classes aren't part of a hierarchy, use
  [Extract Superclass <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/extract-superclass)
  in order to create a single superclass for these classes that maintains all
  the previous functionality.

  + If it's difficult or impossible to create a superclass, use
  [Extract Class](#extract-class) in one class and use the new component in the
  other.

- If a large number of conditional expressions are present and perform the same
code (differing only in their conditions), merge these operators into a single
condition using [Consolidate Conditional Expression](#consolidate-conditional-expression)
and use [Extract Method](#extract-method) to place the condition in a separate
method with an easy-to-understand name.

- If the same code is performed in all branches of a conditional expression:
place the identical code outside of the condition tree by using
[Consolidate Duplicate Conditional Fragments](#consolidate-duplicate-conditional-fragments).

#### Payoff

- Merging duplicate code simplifies the structure of your code and makes it
shorter.

- Simplification + shortness = code that's easier to simplify and cheaper to
support.

#### When to Ignore

In very rare cases, merging two identical fragments of code can make the code
less intuitive and obvious.

### Lazy Class

#### Signs and Symptoms

Understanding and maintaining classes always costs time and money. So if a class
doesn't do enough to earn your attention, it should be deleted.

![https://refactoring.guru/images/refactoring/content/smells/lazy-class-01.png](https://refactoring.guru/images/refactoring/content/smells/lazy-class-01.png)

#### Reasons for the Problem

Perhaps a class was designed to be fully functional but after some of the
refactoring it has become ridiculously small.

Or perhaps it was designed to support future development work that never got
done.

#### Treatment

- Components that are near-useless should be given the
[Inline Class](#inline-class) treatment.

- For subclasses with few functions, try
[Collapse Hierarchy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/collapse-hierarchy).

#### Payoff

- Reduced code size.

- Easier maintenance.

#### When to Ignore

Sometimes a *Lazy Class* is created in order to delineate intentions for future
development, In this case, try to maintain a balance between clarity and
simplicity in your code.

### Data Class

#### Signs and Symptoms

A data class refers to a class that contains only fields and crude methods for
accessing them (getters and setters). These are simply containers for data used
by other classes. These classes don't contain any additional functionality and
can't independently operate on the data that they own.

![https://refactoring.guru/images/refactoring/content/smells/data-class-01.png](https://refactoring.guru/images/refactoring/content/smells/data-class-01.png)

#### Reasons for the Problem

It's a normal thing when a newly created class contains only a few public fields
(and maybe even a handful of getters/setters). But the true power of objects is
that they can contain behavior types or operations on their data.

#### Treatment

- If a class contains public fields, use
[Encapsulate Field <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/encapsulate-field)
to hide them from direct access and require that access be performed via getters
and setters only.

- Use
[Encapsulate Collection <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/encapsulate-collection)
for data stored in collections (such as arrays).

- Review the client code that uses the class. In it, you may find functionality
that would be better located in the data class itself. If this is the case, use
[Move Method](#move-method) and [Extract Method](#extract-method) to migrate
this functionality to the data class.

- After the class has been filled with well thought-out methods, you may want to
get rid of old methods for data access that give overly broad access to the
class data. For this,
[Remove Setting Method <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/remove-setting-method)
and
[Hide Method <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/hide-method)
may be helpful.

#### Payoff

- Improves understanding and organization of code. Operations on particular data
are now gathered in a single place, instead of haphazardly throughout the code.

- Helps you to spot duplication of client code.

### Dead Code

#### Signs and Symptoms

A variable, parameter, field, method or class is no longer used (usually because
it's obsolete).

![https://refactoring.guru/images/refactoring/content/smells/dead-code-01.png](https://refactoring.guru/images/refactoring/content/smells/dead-code-01.png)

#### Reasons for the Problem

When requirements for the software have changed or corrections have been made,
nobody had time to clean up the old code.

Such code could also be found in complex conditionals, when one of the branches
becomes unreachable (due to error or other circumstances).

#### Treatment

The quickest way to find dead code is to use a good IDE.

- Delete unused code and unneeded files.

- In the case of an unnecessary class, [Inline Class](#inline-class) or
[Collapse Hierarchy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/collapse-hierarchy)
can be applied if a subclass or superclass is used.

- To remove unneeded parameters, use [Remove Parameter](#remove-parameter).

#### Payoff

- Reduced code size.

- Simpler support.

### Speculative Generality

#### Signs and Symptoms

There's an unused class, method, field or parameter.

![https://refactoring.guru/images/refactoring/content/smells/speculative-generality-01.png](https://refactoring.guru/images/refactoring/content/smells/speculative-generality-01.png)

#### Reasons for the Problem

Sometimes code is created "just in case" to support anticipated future features
that never get implemented. As a result, code becomes hard to understand and
support.

#### Treatment

- For removing unused abstract classes, try
[Collapse Hierarchy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/collapse-hierarchy).

- Unnecessary delegation of functionality to another class can be eliminated via
[Inline Class](#inline-class).

- Unused methods? Use [Inline Method](#inline-method) to get rid of them.

- Methods with unused parameters should be given a look with the help of
[Remove Parameter](#remove-parameter).

- Unused fields can be simply deleted.

#### Payoff

- Slimmer code.

- Easier support.

#### When to Ignore

- If you're working on a framework, it's eminently reasonable to create
functionality not used in the framework itself, as long as the functionality is
needed by the frameworks's users.

- Before deleting elements, make sure that they aren't used in unit tests. This
happens if tests need a way to get certain internal information from a class or
perform special testing-related actions.

### Feature Envy

#### Signs and Symptoms

A method accesses the data of another object more than its own data.

![https://refactoring.guru/images/refactoring/content/smells/feature-envy-01.png](https://refactoring.guru/images/refactoring/content/smells/feature-envy-01.png)

#### Reasons for the Problem

This smell may occur after fields are moved to a data class. If this is the
case, you may want to move the operations on data to this class as well.

#### Treatment

As a basic rule, if things change at the same time, you should keep them in the
same place. Usually data and functions that use this data are changed together
(although exceptions are possible).

- If a method clearly should be moved to another place, use
[Move Method](#move-method).

- If only part of a method accesses the data of another object, use
[Extract Method](#extract-method) to move the part in question.

- If a method uses functions from several other classes, first determine which
class contains most of the data used. Then place the method in this class along
with the other data. Alternatively, use [Extract Method](#extract-method) to
split the method into several parts that can be placed in different places in
different classes.

#### Payoff

- Less code duplication (if the data handling code is put in a central place).

- Better code organization (methods for handling data are next to the actual
data).

#### When to Ignore

Sometimes behavior is purposefully kept separate from the class that holds the
data. The usual advantage of this is the ability to dynamically change the
behavior (see
[Strategy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/design-patterns/strategy),
[Visitor <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/design-patterns/visitor)
and other patterns).

### Message Chains

#### Signs and Symptoms

In code you see a series of calls resembling `$a->b()->c()->d()`.

![https://refactoring.guru/images/refactoring/content/smells/message-chains-01.png](https://refactoring.guru/images/refactoring/content/smells/message-chains-01.png)

#### Reasons for the Problem

A message chain occurs when a client requests another object, that object
requests yet another one, and so on. These chains mean that the client is
dependent on navigation along the class structure. Any changes in these
relationships require modifying the client.

#### Treatment

- To delete a message chain, use
[Hide Delegate <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/hide-delegate).

- Sometimes it's better to think of why the end object is being used. Perhaps it
would make sense to use [Extract Method](#extract-method) for this functionality
and move it to the beginning of the chain, by using [Move Method](#move-method).

#### Payoff

- Reduces dependencies between classes of a chain.

- Reduces the amount of bloated code.

#### When to Ignore

Overly aggressive delegate hiding can cause code in which it's hard to see where
the functionality is actually occurring. Which is another way of saying, avoid
the
[Middle Man <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/middle-man)
smell as well.

## Refactoring

### Extract Method

#### Problem

You have a code fragment that can be grouped together.

![docs/extract-method/before.png](https://user-images.githubusercontent.com/66368562/116717323-2597ac00-a9af-11eb-8acc-c0592daec843.png)

#### Solution

Move this code to a separate new method (or function) and replace the old code
with a call to the method.

![docs/extract-method/after.png](https://user-images.githubusercontent.com/66368562/116717792-ac4c8900-a9af-11eb-90c4-fcd90f14492c.png)

#### Why Refactor

The more lines found in a method, the harder it's to figure out what the method
does. This is the main reason for this refactoring.

Besides eliminating rough edges in your code, extracting methods is also a step
in many other refactoring approaches.

#### Benefits

- More readable code! Be sure to give the new method a name that describes the
method's purpose: `createOrder()`, `renderCustomerInfo()`, etc.

- Less code duplication. Often the code that's found in a method can be reused
in other places in your program. So you can replace duplicates with calls to
your new method.

- Isolates independent parts of code, meaning that errors are less likely (such
as if the wrong variable is modified).

#### How to Refactor

1. Create a new method and name it in a way that makes its purpose
self-evident.

![docs/extract-method/step-1.png](https://user-images.githubusercontent.com/66368562/116717983-df8f1800-a9af-11eb-9650-54645ae0a1ec.png)

2. Copy the relevant code fragment to your new method. Delete the fragment from
its old location and put a call for the new method there instead.
Find all variables used in this code fragment. If they're declared inside the
fragment and not used outside of it, simply leave them unchanged—they'll
become local variables for the new method.

Copy the relevant code fragment to the new method:

![docs/extract-method/step-2.png](https://user-images.githubusercontent.com/66368562/116718039-f2095180-a9af-11eb-8075-ad29d68724e1.png)

Call the new method instead:

![docs/extract-method/step-3.png](https://user-images.githubusercontent.com/66368562/116718046-f2a1e800-a9af-11eb-821a-4578d2338aea.png)

A little more of refactoring and the final result:

![docs/extract-method/after.png](https://user-images.githubusercontent.com/66368562/116717792-ac4c8900-a9af-11eb-90c4-fcd90f14492c.png)

3. If the variables are declared prior to the code that you're extracting, you
will need to pass these variables to the parameters of your new method in order
to use the values previously contained in them. Sometimes it's easier to get
rid of these variables by resorting to
[Replace Temp with Query](#replace-temp-with-query).

4. If you see that a local variable changes in your extracted code in some way,
this may mean that this changed value will be needed later in your main method.
Double-check! And if this is indeed the case, return the value of this variable
to the main method to keep everything functioning.

#### Eliminates smell

- [Duplicate Code](#duplicate-code)
- [Long Method](#long-method)
- [Feature Envy](#feature-envy)
- [Switch Statements](#switch-statements)
- [Message Chains](#message-chains)
- [Comments](#comments)
- [Data Class](#data-class)

### Inline Method

#### Problem

When a method body is more obvious than the method itself, use this technique.

![docs/inline-method/before.png](https://user-images.githubusercontent.com/66368562/116718145-0cdbc600-a9b0-11eb-952e-9c37078bbc1e.png)

#### Solution

Replace calls to the method with the method's content and delete the method itself.

![docs/inline-method/after.png](https://user-images.githubusercontent.com/66368562/116718137-0c432f80-a9b0-11eb-9d82-51e233801e5a.png)

#### Why Refactor

A method simply delegates to another method. In itself, this delegation is no
problem. But when there are many such methods, they become a confusing tangle
that's hard to sort through.

Often methods aren't too short originally, but become that way as changes are
made to the program. So don't be shy about getting rid of methods that have
outlived their use.

#### Benefits

By minimizing the number of unneeded methods, you make the code more
straightforward.

#### How to Refactor

1. Make sure that the method isn't redefined in subclasses. If the method is
redefined, refrain from this technique.

2. Find all calls to the method. Replace these calls with the content of the method.

![docs/inline-method/step-1.png](https://user-images.githubusercontent.com/66368562/116718148-0cdbc600-a9b0-11eb-8f84-28dbe3b46ba7.png)
![docs/inline-method/step-2.png](https://user-images.githubusercontent.com/66368562/116718151-0d745c80-a9b0-11eb-87f1-890f2acced69.png)

3. Delete the method.

![docs/inline-method/after.png](https://user-images.githubusercontent.com/66368562/116718137-0c432f80-a9b0-11eb-9d82-51e233801e5a.png)

#### Eliminates smell

- [Speculative Generality](#speculative-generality)

### Extract Variable

#### Problem

You have an expression that's hard to understand.

![docs/extract-variable/before.png](https://user-images.githubusercontent.com/66368562/116718321-38f74700-a9b0-11eb-864c-1f8c2263c916.png)

#### Solution

Place the result of the expression or its parts in separate variables that are
self-explanatory.

![docs/extract-variable/after.png](https://user-images.githubusercontent.com/66368562/116718317-385eb080-a9b0-11eb-86b6-e666b9a6aa77.png)

#### Why Refactor

The main reason for extracting variables is to make a complex expression more
understandable, by dividing it into its intermediate parts. These could be:

- Condition of the `if()` operator or a part of the `?:` operator in C-based
languages

- A long arithmetic expression without intermediate results

- Long multipart lines

Extracting a variable may be the first step towards performing
[Extract Method](#extract-method) if you see that the extracted expression is
used in other places in your code.

#### Benefits

More readable code! Try to give the extracted variables good names that announce
the variable's purpose loud and clear. More readability, fewer long-winded
comments. Go for names like `customerTaxValue`, `cityUnemploymentRate`,
`clientSalutationString`, etc.

#### Drawbacks

- More variables are present in your code. But this is counterbalanced by the
ease of reading your code.

- When refactoring conditional expressions, remember that the compiler will most
likely optimize it to minimize the amount of calculations needed to establish
the resulting value. Say you have a following expression `if (a() || b()) ....`
The program won't call the method b if the method a returns true because the
resulting value will still be true, no matter what value returns b.

- However, if you extract parts of this expression into variables, both methods
will always be called, which might hurt performance of the program, especially
if these methods do some heavyweight work.

#### How to Refactor

1. Insert a new line before the relevant expression and declare a new variable
there. Assign part of the complex expression to this variable.

2. Replace that part of the expression with the new variable.

3. Repeat the process for all complex parts of the expression.

Also you can achieve this by using tools from modern IDEs, for example in
VSCode:

1. Select the fragment you want to create a variable for, press `ctrl+.` then
click in the "Extract to constant in enclosing scope" item.

![docs/extract-variable/step-1.png](https://user-images.githubusercontent.com/66368562/116718323-38f74700-a9b0-11eb-9031-e5db031f8582.png)

2. Give a meaningful name to the created variable.

![docs/extract-variable/step-2.png](https://user-images.githubusercontent.com/66368562/116718324-398fdd80-a9b0-11eb-9663-f9938b390e31.png)

3. Done! The refactored code will looks like this:

![docs/extract-variable/after.png](https://user-images.githubusercontent.com/66368562/116718317-385eb080-a9b0-11eb-86b6-e666b9a6aa77.png)

#### Eliminates smell

- [Comments](#comments)

### Inline Temp

#### Problem

You have a temporary variable that's assigned the result of a simple expression
and nothing more.

![docs/inline-temp/before.png](https://user-images.githubusercontent.com/66368562/116718452-5a583300-a9b0-11eb-8cf7-0a637d877333.png)

#### Solution

Replace the references to the variable with the expression itself.

![docs/inline-temp/after.png](https://user-images.githubusercontent.com/66368562/116718454-5af0c980-a9b0-11eb-9b62-27e0867907eb.png)

#### Why Refactor

Inline local variables are almost always used as part of
[Replace Temp with Query](#replace-temp-with-query) or to pave the way for
[Extract Method](#extract-method).

#### Benefits

This refactoring technique offers almost no benefit in and of itself. However,
if the variable is assigned the result of a method, you can marginally improve
the readability of the program by getting rid of the unnecessary variable.

#### Drawbacks

Sometimes seemingly useless temps are used to cache the result of an expensive
operation that's reused several times. So before using this refactoring
technique, make sure that simplicity won't come at the cost of performance.

#### How to Refactor

1. Find all places that use the variable. Instead of the variable, use the
expression that had been assigned to it.

2. Delete the declaration of the variable and its assignment line.

### Replace Temp with Query

#### Problem

You place the result of an expression in a local variable for later use in your
code.

![docs/replace-temp-with-query/before.png](https://user-images.githubusercontent.com/66368562/116718581-7fe53c80-a9b0-11eb-97d2-edf7b2b30fa2.png)

#### Solution

Move the entire expression to a separate method and return the result from it.
Query the method instead of using a variable. Incorporate the new method in
other methods, if necessary.

![docs/replace-temp-with-query/after.png](https://user-images.githubusercontent.com/66368562/116718580-7f4ca600-a9b0-11eb-9bb7-d27062a00eb8.png)

#### Why Refactor

This refactoring can lay the groundwork for applying
[Extract Method](#extract-method) for a portion of a very long method.

The same expression may sometimes be found in other methods as well, which is
one reason to consider creating a common method.

#### Benefits

Code readability. It's much easier to understand the purpose of the method
`getTax()` than the line `orderPrice() * 0.2`.

Slimmer code via deduplication, if the line being replaced is used in multiple
methods.

#### Good to Know

##### Performance

This refactoring may prompt the question of whether this approach is liable to
cause a performance hit. The honest answer is: yes, it is, since the resulting
code may be burdened by querying a new method. But with today's fast CPUs and
excellent compilers, the burden will almost always be minimal. By contrast,
readable code and the ability to reuse this method in other places in program
code—thanks to this refactoring approach—are very noticeable benefits.

Nonetheless, if your temp variable is used to cache the result of a truly
time-consuming expression, you may want to stop this refactoring after
extracting the expression to a new method.

#### How to Refactor

1. Make sure that a value is assigned to the variable once and only once within
the method. If not, use [Split Temporary Variable](#split-temporary-variable) to
ensure that the variable will be used only to store the result of your
expression.

2. Use [Extract Method](#extract-method) to place the expression of interest in
a new method. Make sure that this method only returns a value and doesn't change
the state of the object. If the method affects the visible state of the object,
use [Separate Query from Modifier](#separate-query-from-modifier).

![docs/replace-temp-with-query/step-1.png](https://user-images.githubusercontent.com/66368562/116718577-7eb40f80-a9b0-11eb-9569-6801aff1fabd.png)

3. Replace the variable with a query to your new method.

![docs/replace-temp-with-query/after.png](https://user-images.githubusercontent.com/66368562/116718580-7f4ca600-a9b0-11eb-9bb7-d27062a00eb8.png)

#### Eliminates smell

- [Long Method](#long-method)
- [Duplicate Code](#duplicate-code)

### Split Temporary Variable

#### Problem

You have a local variable that's used to store various intermediate values
inside a method (except for cycle variables).

![docs/split-temporary-variable/before.png](https://user-images.githubusercontent.com/66368562/116718713-a4d9af80-a9b0-11eb-8e22-95ec06d833db.png)

#### Solution

Use different variables for different values. Each variable should be
responsible for only one particular thing.

![docs/split-temporary-variable/after.png](https://user-images.githubusercontent.com/66368562/116718708-a4411900-a9b0-11eb-8170-7467e8a5e2a0.png)

#### Why Refactor

If you're skimping on the number of variables inside a function and reusing
them for various unrelated purposes, you're sure to encounter problems as soon
as you need to make changes to the code containing the variables. You will have
to recheck each case of variable use to make sure that the correct values are
used.

#### Benefits

- Each component of the program code should be responsible for one and one thing
only. This makes it much easier to maintain the code, since you can easily
replace any particular thing without fear of unintended effects.

- Code becomes more readable. If a variable was created long ago in a rush, it
probably has a name that doesn't explain anything: `k`, `a2`, `value`, etc. But
you can fix this situation by naming the new variables in an understandable,
self-explanatory way. Such names might resemble `customerTaxValue`,
`cityUnemploymentRate`, `clientSalutationString` and the like.

- This refactoring technique is useful if you anticipate using
[Extract Method](#extract-method) later.

#### How to Refactor

1. Find the first place in the code where the variable is given a value. Here
you should rename the variable with a name that corresponds to the value being
assigned.

![docs/split-temporary-variable/step-1.png](https://user-images.githubusercontent.com/66368562/116718715-a5724600-a9b0-11eb-8ed6-7947807e44fe.png)

2. Use the new name instead of the old one in places where this value of the
variable is used.

![docs/split-temporary-variable/step-2.png](https://user-images.githubusercontent.com/66368562/116718718-a60adc80-a9b0-11eb-9729-d320c956001a.png)

3. Repeat as needed for places where the variable is assigned a different value.

![docs/split-temporary-variable/after.png](https://user-images.githubusercontent.com/66368562/116718708-a4411900-a9b0-11eb-8170-7467e8a5e2a0.png)

### Remove Assignments to Parameters

#### Problem

Some value is assigned to a parameter inside method's body.

![docs/remove-assignments-to-parameters/before.png](https://user-images.githubusercontent.com/66368562/116728291-166b2b00-a9bc-11eb-83ff-722af2ed5feb.png)

#### Solution

Use a local variable instead of a parameter.

![docs/remove-assignments-to-parameters/after.png](https://user-images.githubusercontent.com/66368562/116728288-1539fe00-a9bc-11eb-8d19-bf963d12ff15.png)

#### Why Refactor

The reasons for this refactoring are the same as for
[Split Temporary Variable](#split-temporary-variable), but in this case we're
dealing with a parameter, not a local variable.

First, if a parameter is passed via reference, then after the parameter value is
changed inside the method, this value is passed to the argument that requested
calling this method. Very often, this occurs accidentally and leads to
unfortunate effects. Even if parameters are usually passed by value (and not by
reference) in your programming language, this coding quirk may alienate those
who are unaccustomed to it.

Second, multiple assignments of different values to a single parameter make it
difficult for you to know what data should be contained in the parameter at any
particular point in time. The problem worsens if your parameter and its contents
are documented but the actual value is capable of differing from what's expected
inside the method.

#### Benefits

- Each element of the program should be responsible for only one thing. This
makes code maintenance much easier going forward, since you can safely replace
code without any side effects.

- This refactoring helps to extract repetitive code to separate methods (see
[Extract Method](#extract-method)).

#### How to Refactor

1. Create a local variable and assign the initial value of your parameter.

2. In all method code that follows this line, replace the parameter with your
new local variable.

![docs/remove-assignments-to-parameters/step-1.png](https://user-images.githubusercontent.com/66368562/116728294-166b2b00-a9bc-11eb-981c-827cb49ca162.png)

### Replace Method with Method Object

#### Problem

You have a long method in which the local variables are so intertwined that you
can't apply Extract Method.

```ts
class Order {
  // ...
  price(): number {
    let primaryBasePrice;
    let secondaryBasePrice;
    let tertiaryBasePrice;
    // Perform long computation.
  }
}
```

#### Solution

Transform the method into a separate class so that the local variables become
fields of the class. Then you can split the method into several methods within
the same class.

```ts
class Order {
  // ...
  price(): number {
    return new PriceCalculator(this).compute();
  }
}

class PriceCalculator {
  private _primaryBasePrice: number;
  private _secondaryBasePrice: number;
  private _tertiaryBasePrice: number;
  
  constructor(order: Order) {
    // Copy relevant information from the
    // order object.
  }
  
  compute(): number {
    // Perform long computation.
  }
}
```

#### Why Refactor

A method is too long and you can't separate it due to tangled masses of local
variables that are hard to isolate from each other.

The first step is to isolate the entire method into a separate class and turn
its local variables into fields of the class.

Firstly, this allows isolating the problem at the class level. Secondly, it
paves the way for splitting a large and unwieldy method into smaller ones that
wouldn't fit with the purpose of the original class anyway.

#### Benefits

Isolating a long method in its own class allows stopping a method from
ballooning in size. This also allows splitting it into submethods within the
class, without polluting the original class with utility methods.

#### Drawbacks

Another class is added, increasing the overall complexity of the program.

#### How to Refactor

1. Create a new class. Name it based on the purpose of the method that you're
refactoring.

2. In the new class, create a private field for storing a reference to an
instance of the class in which the method was previously located. It could be
used to get some required data from the original class if needed.

3. Create a separate private field for each local variable of the method.

4. Create a constructor that accepts as parameters the values of all local
variables of the method and also initializes the corresponding private fields.

5. Declare the main method and copy the code of the original method to it,
replacing the local variables with private fields.

6. Replace the body of the original method in the original class by creating a
method object and calling its main method.

#### Eliminates smell

- [Long Method](#long-method)

### Substitute Algorithm

#### Problem

So you want to replace an existing algorithm with a new one?

![docs/substitute-algorithm/before.png](https://user-images.githubusercontent.com/66368562/116730133-7b278500-a9be-11eb-9376-9a5e95bd639f.png)

#### Solution

Replace the body of the method that implements the algorithm with a new algorithm.

![docs/substitute-algorithm/after.png](https://user-images.githubusercontent.com/66368562/116730132-7a8eee80-a9be-11eb-9c4d-f5fe5ee01919.png)

#### Why Refactor

1. Gradual refactoring isn't the only method for improving a program. Sometimes
a method is so cluttered with issues that it's easier to tear down the method
and start fresh. And perhaps you have found an algorithm that's much simpler and
more efficient. If this is the case, you should simply replace the old algorithm
with the new one.

2. As time goes on, your algorithm may be incorporated into a well-known library
or framework and you want to get rid of your independent implementation, in
order to simplify maintenance.

3. The requirements for your program may change so heavily that your existing
algorithm can't be salvaged for the task.

#### How to Refactor

1. Make sure that you have simplified the existing algorithm as much as
possible. Move unimportant code to other methods using
[Extract Method](#extract-method). The fewer moving parts in your algorithm,
the easier it's to replace.

2. Create your new algorithm in a new method. Replace the old algorithm with the
new one and start testing the program.

![docs/substitute-algorithm/step-1.png](https://user-images.githubusercontent.com/66368562/116730129-79f65800-a9be-11eb-9a2f-130d28ff1720.png)

3. If the results don't match, return to the old implementation and compare the
results. Identify the causes of the discrepancy. While the cause is often an
error in the old algorithm, it's more likely due to something not working in the
new one.

4. When all tests are successfully completed, delete the old algorithm for good!

![docs/substitute-algorithm/after.png](https://user-images.githubusercontent.com/66368562/116730132-7a8eee80-a9be-11eb-9c4d-f5fe5ee01919.png)

#### Eliminates smell

- [Duplicate Code](#duplicate-code)
- [Long Method](#long-method)

### Move Method

#### Problem

A method is used more in another class than in its own class.

#### Solution

Create a new method in the class that uses the method the most, then move code
from the old method to there. Turn the code of the original method into a
reference to the new method in the other **class or else remove it entirely**.

#### Why Refactor

1. You want to move a method to a class that contains most of the data used by
the method. This makes classes more internally coherent.

2. You want to move a method in order to reduce or eliminate the dependency of
the class calling the method on the class in which it's located. This can be
useful if the calling class is already dependent on the class to which you're
planning to move the method. This **reduces dependency between classes**.

#### How to Refactor

1. Verify all features used by the old method in its class. It may be a good
idea to move them as well. As a rule, if a feature is used only by the method
under consideration, you should certainly move the feature to it. If the feature
is used by other methods too, you should move these methods as well. Sometimes
it's much easier to move a large number of methods than to set up relationships
between them in different classes.

2. Make sure that the method isn't declared in superclasses and subclasses. If
this is the case, you will either have to refrain from moving or else implement
a kind of polymorphism in the recipient class in order to ensure varying
functionality of a method split up among donor classes.

3. Declare the new method in the recipient class. You may want to give a new
name for the method that's more appropriate for it in the new class.

4. Decide how you will refer to the recipient class. You may already have a
field or method that returns an appropriate object, but if not, you will need to
write a new method or field to store the object of the recipient class.

5. Now you have a way to refer to the recipient object and a new method in its
class. With all this under your belt, you can turn the old method into a
reference to the new method.

6. Take a look: can you delete the old method entirely? If so, place a reference
to the new method in all places that use the old one.

#### Eliminates smell

- [Shotgun Surgery](#shotgun-surgery)
- [Feature Envy](#feature-envy)
- [Switch Statements](#switch-statements)
- [Parallel Inheritance Hierarchies <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/parallel-inheritance-hierarchies)
- [Message Chains](#message-chains)
- [Inappropriate Intimacy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/inappropriate-intimacy)
- [Data Class](#data-class)

### Move Field

#### Problem

A field is used more in another class than in its own class.

#### Solution

Create a field in a new class and redirect all users of the old field to it.

#### Why Refactor

Often fields are moved as part of the [Extract Class](#extract-class)
technique. Deciding which class to leave the field in can be tough. Here is our
rule of thumb: **put a field in the same place as the methods that use it** (or
else where most of these methods are).

This rule will help in other cases when a field is simply located in the wrong
place.

#### How to Refactor

1. If the field is public, refactoring will be much easier if you make the field
private and provide public access methods (for this, you can use
[Encapsulate Field <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/encapsulate-field)).

2. Create the same field with access methods in the recipient class.

3. Decide how you will refer to the recipient class. You may already have a
field or method that returns the appropriate object; if not, you will need to
write a new method or field to store the object of the recipient class.

4. Replace all references to the old field with appropriate calls to methods in
the recipient class. If the field isn't private, take care of this in the
superclass and subclasses.

5. Delete the field in the original class.

#### Eliminates smell

- [Shotgun Surgery](#shotgun-surgery)
- [Parallel Inheritance Hierarchies <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/parallel-inheritance-hierarchies)
- [Inappropriate Intimacy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/inappropriate-intimacy)

### Extract Class

#### Problem

When one class does the work of two, awkwardness results.

> In this example we have a class responsible to make a call to a web server,
deal with the retrieved data then update the UI with the value.

![docs/extract-class/before.png](https://user-images.githubusercontent.com/66368562/116730196-96929000-a9be-11eb-9569-00a949311f91.png)

#### Solution

Instead, create a new class and place the fields and methods responsible for the
relevant functionality in it.

![docs/extract-class/after-1.png](https://user-images.githubusercontent.com/66368562/116730202-97c3bd00-a9be-11eb-9842-7829a6fe551e.png)
![docs/extract-class/after-2.png](https://user-images.githubusercontent.com/66368562/116730206-985c5380-a9be-11eb-972b-ad3d756cfee5.png)

#### Why Refactor

Classes always start out clear and easy to understand. They do their job and
mind their own business as it were, without butting into the work of other
classes. But as the program expands, a method is added and then a field... and
eventually, some classes are performing more responsibilities than ever
envisioned.

#### Benefits

- This refactoring method will help maintain adherence to the Single
Responsibility Principle. The code of your classes will be more obvious and
understandable.

- Single-responsibility classes are more reliable and tolerant of changes. For
example, say that you have a class responsible for ten different things. When
you change this class to make it better for one thing, you risk breaking it for
the nine others.

#### How to Refactor

Before starting, decide on how exactly you want to split up the responsibilities
of the class.

1. Create a new class to contain the relevant functionality.

  ![docs/extract-class/step-1.png](https://user-images.githubusercontent.com/66368562/116730200-972b2680-a9be-11eb-98c1-7a6eea566f19.png)

2. Create a relationship between the old class and the new one. Optimally, this
relationship is unidirectional; this allows reusing the second class without any
issues. Nonetheless, if you think that a two-way relationship is necessary, this
can always be set up.

  ![docs/extract-class/step-2.png](https://user-images.githubusercontent.com/66368562/116730201-97c3bd00-a9be-11eb-9d10-e98d72420454.png)

3. Use [Move Field](https://refactoring.guru/move-field) and
[Move Method](https://refactoring.guru/move-method) for each field and method
that you have decided to move to the new class. For methods, start with private
ones in order to reduce the risk of making a large number of errors. Try to
relocate just a little bit at a time and test the results after each move, in
order to avoid a pileup of error-fixing at the very end.<br><br>
After you're done moving, take one more look at the resulting classes. An old
class with changed responsibilities may be renamed for increased clarity. Check
again to see whether you can get rid of two-way class relationships, if any are
present.

  ![docs/extract-class/after-1.png](https://user-images.githubusercontent.com/66368562/116730202-97c3bd00-a9be-11eb-9842-7829a6fe551e.png)

  ![docs/extract-class/after-2.png](https://user-images.githubusercontent.com/66368562/116730206-985c5380-a9be-11eb-972b-ad3d756cfee5.png)

4. Also give thought to accessibility to the new class from the outside. You can
hide the class from the client entirely by making it private, managing it via
the fields from the old class. Alternatively, you can make it a public one by
allowing the client to change values directly. Your decision here depends on how
safe it's for the behavior of the old class when unexpected direct changes are
made to the values in the new class.

#### Eliminates smell

- [Duplicate Code](#duplicate-code)
- [Large Class](#large-class)
- [Divergent Change](#divergent-change)
- [Data Clumps <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/data-clumps)
- [Primitive Obsession](#primitive-obsession)
- [Temporary Field](#temporary-field)
- [Inappropriate Intimacy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/inappropriate-intimacy)

### Inline Class

#### Problem

A class does almost nothing and isn't responsible for anything, and no
additional responsibilities are planned for it.

![docs/inline-class/before.png](https://user-images.githubusercontent.com/66368562/116730417-dbb6c200-a9be-11eb-97b1-2528b1d75115.png)

#### Solution

Move all features from the class to another one.

![docs/inline-class/after.png](https://user-images.githubusercontent.com/66368562/116730416-db1e2b80-a9be-11eb-8408-b86e95b24fb4.png)

#### Why Refactor

Often this technique is needed after the features of one class are
"transplanted" to other classes, leaving that class with little to do.

#### Benefits

Eliminating needless classes frees up operating memory on the computer—and
bandwidth in your head.

#### How to Refactor

1. In the recipient class, create the public fields and methods present in the
donor class. Methods should refer to the equivalent methods of the donor class.

![docs/inline-class/step-1.png](https://user-images.githubusercontent.com/66368562/116730412-d9ecfe80-a9be-11eb-9e20-b482910dd35f.png)

2. Replace all references to the donor class with references to the fields and
methods of the recipient class.

![docs/inline-class/after.png](https://user-images.githubusercontent.com/66368562/116730416-db1e2b80-a9be-11eb-8408-b86e95b24fb4.png)

3. Now test the program and make sure that no errors have been added. If tests
show that everything is working A-OK, start using [Move Method](#move-method)
and [Move Field](#move-field) to completely transplant all functionality to the
recipient class from the original one. Continue doing so until the original
class is completely empty.

4. Delete the original class.

#### Eliminates smell

+ [Shotgun Surgery](#shotgun-surgery)
+ [Lazy Class](#lazy-class)
+ [Speculative Generality](#speculative-generality)

### Introduce Foreign Method

#### Problem

A utility class doesn't contain the method that you need and you can't add the
method to the class.

![docs/introduce-foreign-method/before.png](https://user-images.githubusercontent.com/66368562/116730504-f38e4600-a9be-11eb-97c3-294747eef8e1.png)

#### Solution

Add the method to a client class and pass an object of the utility class to it
as an argument.

![docs/introduce-foreign-method/after.png](https://user-images.githubusercontent.com/66368562/116730505-f426dc80-a9be-11eb-8eb4-d30e71766399.png)

#### Why Refactor

You have code that uses the data and methods of a certain class. You realize
that the code will look and work much better inside a new method in the class.
But you can't add the method to the class because, for example, the class is
located in a third-party library.

This refactoring has a big payoff when the code that you want to move to the
method is repeated several times in different places in your program.

Since you're passing an object of the utility class to the parameters of the new
method, you have access to all of its fields. Inside the method, you can do
practically everything that you want, as if the method were part of the utility
class.

#### Benefits

Removes code duplication. If your code is repeated in several places, you can
replace these code fragments with a method call. This is better than duplication
even considering that the foreign method is located in a suboptimal place.

#### Drawbacks

The reasons for having the method of a utility class in a client class won't
always be clear to the person maintaining the code after you. If the method can
be used in other classes, you could benefit by creating a wrapper for the
utility class and placing the method there. This is also beneficial when there
are several such utility methods.
[Introduce Local Extension](#introduce-local-extension) can help with this.

#### How to Refactor

1. Create a new method in the client class.

2. In this method, create a parameter to which the object of the utility class
will be passed. If this object can be obtained from the client class, you don't
have to create such a parameter.

3. Extract the relevant code fragments to this method and replace them with
method calls.

4. Be sure to leave the Foreign method tag in the comments for the method along
with the advice to place this method in a utility class if such becomes possible
later. This will make it easier to understand why this method is located in this
particular class for those who'll be maintaining the software in the future.

#### Eliminates smell

- [Incomplete Library Class <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/incomplete-library-class)

### Introduce Local Extension

#### Problem

A utility class doesn't contain some methods that you need. But you can't add
these methods to the class.

![docs/introduce-local-extension/before.png](https://user-images.githubusercontent.com/66368562/116730601-13256e80-a9bf-11eb-821a-51837ae50bb4.png)

#### Solution

Create a new class containing the methods and make it either the child or
wrapper of the utility class.

![docs/introduce-local-extension/after.png](https://user-images.githubusercontent.com/66368562/116730605-13be0500-a9bf-11eb-83ce-92901593387e.png)
![docs/introduce-local-extension/after-2.png](https://user-images.githubusercontent.com/66368562/116730608-13be0500-a9bf-11eb-8633-63ac839e9118.png)

#### Why Refactor

The class that you're using doesn't have the methods that you need. What's
worse, you can't add these methods (because the classes are in a third-party
library, for example). There are two ways out:

- Create a **subclass** from the relevant class, containing the methods and
inheriting everything else from the parent class. This way is easier but is
sometimes blocked by the utility class itself (due to `final`).

- Create a **wrapper** class that contains all the new methods and elsewhere
will delegate to the related object from the utility class. This method is more
work since you need not only code to maintain the relationship between the
wrapper and utility object, but also a large number of simple delegating methods
in order to emulate the public interface of the utility class.

#### Benefits

By moving additional methods to a separate extension class (wrapper or
subclass), you avoid gumming up client classes with code that doesn't fit.
Program components are more coherent and are more reusable.

#### How to Refactor

1. Create a new extension class:

    + Option A: Make it a child of the utility class.

    + Option B: If you have decided to make a wrapper, create a field in it for
    storing the utility class object to which delegation will be made. When
    using this option, you will need to also create methods that repeat the
    public methods of the utility class and contain simple delegation to the
    methods of the utility object.

2. Create a constructor that uses the parameters of the constructor of the
utility class.

3. Also create an alternative "converting" constructor that takes only the
object of the original class in its parameters. This will help to substitute the
extension for the objects of the original class.

4. Create new extended methods in the class. Move foreign methods from other
classes to this class or else delete the foreign methods if their functionality
is already present in the extension.

5. Replace use of the utility class with the new extension class in places where
its functionality is needed.

#### Eliminates smell

- [Incomplete Library Class <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/incomplete-library-class)

### Replace Array with Object

> This refactoring technique is a special case of
> [Replace Data Value with Object <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/replace-data-value-with-object).

#### Problem

You have an array that contains various types of data.

![docs/replace-array-with-object/before.png](https://user-images.githubusercontent.com/66368562/116730752-3ea85900-a9bf-11eb-8992-e9b461df112c.png)

#### Solution

Replace the array with an object that will have separate fields for each
element.

![docs/replace-array-with-object/after.png](https://user-images.githubusercontent.com/66368562/116730751-3e0fc280-a9bf-11eb-909c-5907f1204b4e.png)

#### Why Refactor

Arrays are an excellent tool for storing data and collections of a single type.
But if you use an array like post office boxes, storing the username in box 1
and the user's address in box 14, you will someday be very unhappy that you did.
This approach leads to catastrophic failures when somebody puts something in the
wrong "box" and also requires your time for figuring out which data is stored
where.

#### Benefits

- In the resulting class, you can place all associated behaviors that had been
previously stored in the main class or elsewhere.

- The fields of a class are much easier to document than the elements of an
array.

#### How to Refactor

1. Create the new class that will contain the data from the array. Place the
array itself in the class as a public field.

    ![docs/replace-array-with-object/step-1.png](https://user-images.githubusercontent.com/66368562/116730755-3ea85900-a9bf-11eb-800d-5e871522bb96.png)

2. Create a field for storing the object of this class in the original class.
Don't forget to also create the object itself in the place where you initiated
the data array.

    ![docs/replace-array-with-object/step-2.png](https://user-images.githubusercontent.com/66368562/116730756-3f40ef80-a9bf-11eb-98fb-ed32591121c1.png)

3. In the new class, create access methods one by one for each of the array
elements. Give them self-explanatory names that indicate what they do. At the
same time, replace each use of an array element in the main code with the
corresponding access method.

    ![docs/replace-array-with-object/step-3.1.png](https://user-images.githubusercontent.com/66368562/116730744-3cde9580-a9bf-11eb-8f42-7fb0528d6a12.png)<br>
    ![docs/replace-array-with-object/step-3.2.png](https://user-images.githubusercontent.com/66368562/116730746-3d772c00-a9bf-11eb-8057-6f3ba5c7f905.png)

4. When access methods have been created for all elements, make the array
private.

5. For each element of the array, create a private field in the class and then
change the access methods so that they use this field instead of the array.

    ![docs/replace-array-with-object/step-4.png](https://user-images.githubusercontent.com/66368562/116730748-3d772c00-a9bf-11eb-9ad6-58a25bc72054.png)

6. When all data has been moved, delete the array.

    ![docs/replace-array-with-object/step-5.png](https://user-images.githubusercontent.com/66368562/116730750-3e0fc280-a9bf-11eb-8160-fa4ff0346da6.png)

#### Eliminates smell

- [Primitive Obsession](#primitive-obsession)

### Duplicate Observed Data

#### Problem

Is domain data stored in classes responsible for the GUI?

#### Solution

Then it's a good idea to separate the data into separate classes, ensuring
connection and synchronization between the domain class and the GUI.

#### Why Refactor

You want to have multiple interface views for the same data (for example, you
have both a desktop app and a mobile app). If you fail to separate the GUI from
the domain, you will have a very hard time avoiding code duplication and a large
number of mistakes.

#### Benefits

- You split responsibility between business logic classes and presentation
classes (cf. the *Single Responsibility Principle*), which makes your program
more readable and understandable.

- If you need to add a new interface view, create new presentation classes; you
don't need to touch the code of the business logic (cf. the *Open/Closed
Principle*).

- Now different people can work on the business logic and the user interfaces.

#### When Not to Use

- This refactoring technique, which in its classic form is performed using the
[Observer <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/design-patterns/observer)
template, isn't applicable for web apps, where all classes are recreated between
queries to the web server.

- All the same, the general principle of extracting business logic into separate
classes can be justified for web apps as well. But this will be implemented
using different refactoring techniques depending on how your system is designed.

#### How to Refactor

1. Hide direct access to domain data in the *GUI class*. For this, it's best to
use [Self Encapsulate Field <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/self-encapsulate-field).
So you create the getters and setters for this data.

2. In handlers for *GUI class* events, use setters to set new field values. This
will let you pass these values to the associated *domain object*.

3. Create a domain class and copy necessary fields from the *GUI class* to it.
Create getters and seters for all these fields.

4. Create an Observer pattern for these two classes:

    - In the *domain class*, create an array for storing observer objects (*GUI
    objects*), as well as methods for registering, deleting and notifying them.

    - In the *GUI class*, create a field for storing references to the *domain
    class* as well as the `update()` method, which will be reacting to changes
    in the object and update the values of fields in the *GUI class*. Note that
    value updates should be established directly in the method, in order to
    avoid recursion.

    - In the *GUI class* constructor, create an instance of *domain class* and
    save it in the field you have created. Register the *GUI object* as an
    observer in the *domain object*.

    - In the setters for *domain class* fields, call the method for notifying
    the observer (in other words, method for updating in the *GUI class*), in
    order to pass the new values to the GUI.

    - Change the setters of the *GUI class* fields so that they set new values
    in the domain object directly. Watch out to make sure that values aren't set
    through a domain class setter—otherwise infinite recursion will result.

#### Eliminates smell

- [Large Class](#large-class)

### Replace Magic Number with Symbolic Constant

#### Problem

Your code uses a number that has a certain meaning to it.

```ts
potentialEnergy(mass: number, height: number): number {
  return mass * height * 9.81;
}
```

#### Solution

Replace this number with a constant that has a human-readable name explaining
the meaning of the number.

```ts
static const GRAVITATIONAL_CONSTANT = 9.81;

potentialEnergy(mass: number, height: number): number {
  return mass * height * GRAVITATIONAL_CONSTANT;
}
```

#### Why Refactor

A magic number is a numeric value that's encountered in the source but has no
obvious meaning. This "anti-pattern" makes it harder to understand the program
and refactor the code.

Yet more difficulties arise when you need to change this magic number. Find and
replace won't work for this: the same number may be used for different purposes
in different places, meaning that you will have to verify every line of code
that uses this number.

#### Benefits

- The symbolic constant can serve as live documentation of the meaning of its
value.

- It's much easier to change the value of a constant than to search for this
number throughout the entire codebase, without the risk of accidentally changing
the same number used elsewhere for a different purpose.

- Reduce duplicate use of a number or string in the code. This is especially
important when the value is complicated and long (such as `3.14159` or
`0xCAFEBABE`).

#### Good to Know

**Not all numbers are magical.**

If the purpose of a number is obvious, there's no need to replace it. A classic
example is:

```js
for (i = 0; i < сount; i++) { ... }
```

#### Alternatives

1. Sometimes a magic number can be replaced with method calls. For example, if
you have a magic number that signifies the number of elements in a collection,
you don't need to use it for checking the last element of the collection.
Instead, use the standard method for getting the collection length.

2. Magic numbers are sometimes used as type code. Say that you have two types of
users and you use a number field in a class to specify which is which:
administrators are `1` and ordinary users are `2`.

    In this case, you should use one of the refactoring methods to avoid type code:

    - [Replace Type Code with Class](#replace-type-code-with-class)
    - [Replace Type Code with Subclasses](#replace-type-code-with-subclasses)
    - [Replace Type Code with State/Strategy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/replace-type-code-with-state-strategy)

#### How to Refactor

1. Declare a constant and assign the value of the magic number to it.

2. Find all mentions of the magic number.

3. For each of the numbers that you find, double-check that the magic number in
this particular case corresponds to the purpose of the constant. If yes, replace
the number with your constant. This is an important step, since the same number
can mean absolutely different things (and replaced with different constants, as
the case may be).

### Replace Type Code with Class

> **What's type code?** Type code occurs when, instead of a separate data type,
> you have a set of numbers or strings that form a list of allowable values for
> some entity. Often these specific numbers and strings are given understandable
> names via constants, which is the reason for why such type code is encountered
> so much.

#### Problem

A class has a field that contains type code. The values of this type aren't used
in operator conditions and don't affect the behavior of the program.

```ts
const USER_ROLE_ADMIN = 1;
const USER_ROLE_ORDINARY = 2;

class User {
  id: number;
  role: number;

  setRoleAsAdmin() {
    this.role = USER_ROLE_ADMIN;
  }
}
```

#### Solution

Create a new class and use its objects instead of the type code values.

```ts
enum UserRole {
  ADMIN,
  ORDINARY
}

class User {
  id: number;
  role: number;

  setRoleAsAdmin() {
    this.role = UserRole.ADMIN;
  }
}
```

#### Why Refactor

One of the most common reasons for type code is working with databases, when a
database has fields in which some complex concept is coded with a number or
string.

For example, you have the class `User` with the field `user_role`, which
contains information about the access privileges of each user, whether
administrator, editor, or ordinary user. So in this case, this information is
coded in the field as `A`, `E`, and `U` respectively.

What are the shortcomings of this approach? The field setters often don't check
which value is sent, which can cause big problems when someone sends unintended
or wrong values to these fields.

In addition, type verification is impossible for these fields. It's possible to
send any number or string to them, which won't be type checked by your IDE and
even allow your program to run (and crash later).

#### Benefits

- We want to turn sets of primitive values—which is what coded types are—into
full-fledged classes with all the benefits that object-oriented programming has
to offer.

- By replacing type code with classes, we allow type hinting for values passed
to methods and fields at the level of the programming language.

    For example, while the compiler previously didn't see difference between
    your numeric constant and some arbitrary number when a value is passed to a
    method, now when data that doesn't fit the indicated type class is passed,
    you're warned of the error inside your IDE.

- Thus we make it possible to move code to the classes of the type. If you
needed to perform complex manipulations with type values throughout the whole
program, now this code can "live" inside one or multiple type classes.

#### When Not to Use

If the values of a coded type are used inside control flow structures (`if`,
`switch`, etc.) and control a class behavior, you should use one of the two
refactoring techniques for type code:

- [Replace Type Code with Subclasses](#replace-type-code-with-subclasses)
- [Replace Type Code with State/Strategy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/replace-type-code-with-state-strategy)

#### How to Refactor

1. Create a new class and give it a new name that corresponds to the purpose of
the coded type. Here we'll call it *type class*.

2. Copy the field containing type code to the *type class* and make it private.
Then create a getter for the field. A value will be set for this field only from
the constructor.

3. For each value of the coded type, create a static method in *type class*.
It'll be creating a new *type class* object corresponding to this value of the
coded type.

4. In the original class, replace the type of the coded field with *type class*.
Create a new object of this type in the constructor as well as in the field
setter. Change the field getter so that it calls the *type class* getter.

5. Replace any mentions of values of the coded type with calls of the relevant
*type class* static methods.

6. Remove the coded type constants from the original class.

#### Eliminates smell

- [Primitive Obsession](#primitive-obsession)

### Replace Type Code with Subclasses

> **What's type code?** Type code occurs when, instead of a separate data type,
> you have a set of numbers or strings that form a list of allowable values for
> some entity. Often these specific numbers and strings are given understandable
> names via constants, which is the reason for why such type code is encountered
> so much.

#### Problem

You have a coded type that directly affects program behavior (values of this
field trigger various code in conditionals).

#### Solution

Create subclasses for each value of the coded type. Then extract the relevant
behaviors from the original class to these subclasses. Replace the control flow
code with polymorphism.

#### Why Refactor

This refactoring technique is a more complicated twist on
[Replace Type Code with Class](#replace-type-code-with-class).

As in the first refactoring method, you have a set of simple values that
constitute all the allowed values for a field. Although these values are often
specified as constants and have understandable names, their use makes your code
very error-prone since they're still primitives in effect. For example, you have
a method that accepts one of these values in the parameters. At a certain
moment, instead of the constant `USER_TYPE_ADMIN` with the value `"ADMIN"`, the
method receives the same string in lower case (`"admin"`), which will cause
execution of something else that the author (you) didn't intend.

Here we're dealing with control flow code such as the conditionals `if`,
`switch` and `?:`. In other words, fields with coded values (such as
`$user->type === self::USER_TYPE_ADMIN`) are used inside the conditions of these
operators. If we were to use
[Replace Type Code with Class](#replace-type-code-with-class) here, all these
control flow constructions would be best moved to a class responsible for the
data type. Ultimately, this would of course create a type class very similar to
the original one, with the same problems as well.

#### Benefits

- Delete the control flow code. Instead of a bulky `switch` in the original
class, move the code to appropriate subclasses. This improves adherence to the
*Single Responsibility Principle* and makes the program more readable in general.

- If you need to add a new value for a coded type, all you need to do is add a
new subclass without touching the existing code (cf. the
`Open/Closed Principle`).

- By replacing type code with classes, we pave the way for type hinting for
methods and fields at the level of the programming language. This wouldn't be
possible using simple numeric or string values contained in a coded type.

#### When Not to Use

- This technique isn't applicable if you already have a class hierarchy. You
can't create a dual hierarchy via inheritance in object-oriented programming.
Still, you can replace type code via composition instead of inheritance. To do
so, use
[Replace Type Code with State/Strategy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/replace-type-code-with-state-strategy).

- If the values of type code can change after an object is created, avoid this
technique. We would have to somehow replace the class of the object itself on
the fly, which isn't possible. Still, an alternative in this case too would be
[Replace Type Code with State/Strategy <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/replace-type-code-with-state-strategy).

#### How to Refactor

1. Use
[Self Encapsulate Field <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/self-encapsulate-field)
to create a getter for the field that contains type code.

2. Make the superclass constructor private. Create a static factory method with
the same parameters as the superclass constructor. It must contain the parameter
that will take the starting values of the coded type. Depending on this
parameter, the factory method will create objects of various subclasses. To do
so, in its code you must create a large conditional but, at least, it'll be the
only one when it's truly necessary; otherwise, subclasses and polymorphism will
do.

3. Create a unique subclass for each value of the coded type. In it, redefine
the getter of the coded type so that it returns the corresponding value of the
coded type.

4. Delete the field with type code from the superclass. Make its getter
abstract.

5. Now that you have subclasses, you can start to move the fields and methods
from the superclass to corresponding subclasses (with the help of
[Push Down Field <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/push-down-field)
and
[Push Down Method <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/push-down-method)).

6. When everything possible has been moved, use
[Replace Conditional with Polymorphism](#replace-conditional-with-polymorphism)
in order to get rid of conditions that use the type code once and for all.

#### Eliminates smell

- [Primitive Obsession](#primitive-obsession)

### Decompose Conditional

#### Problem

You have a complex conditional (`if-then`/`else` or `switch`).

```ts
if (date.before(SUMMER_START) || date.after(SUMMER_END)) {
  charge = quantity * winterRate + winterServiceCharge;
}
else {
  charge = quantity * summerRate;
}
```

#### Solution

Decompose the complicated parts of the conditional into separate methods: the
condition, `then` and `else`.

```ts
if (isSummer(date)) {
  charge = summerCharge(quantity);
}
else {
  charge = winterCharge(quantity);
}
```

#### Why Refactor

The longer a piece of code is, the harder it's to understand. Things become even
more hard to understand when the code is filled with conditions:

- While you're busy figuring out what the code in the `then` block does, you
forget what the relevant condition was.

- While you're busy parsing `else`, you forget what the code in `then` does.

#### Benefits

- By extracting conditional code to clearly named methods, you make life easier
for the person who'll be maintaining the code later (such as you, two months
from now!).

- This refactoring technique is also applicable for short expressions in
conditions. The string `isSalaryDay()` is much prettier and more descriptive
than code for comparing dates.

#### How to Refactor

1. Extract the conditional to a separate method via
[Extract Method](#extract-method).

2. Repeat the process for the `then` and `else` blocks.

#### Eliminates smell

- [Extract Method](#extract-method)

### Consolidate Conditional Expression

#### Problem

You have multiple conditionals that lead to the same result or action.

```ts
disabilityAmount(): number {
  if (seniority < 2) {
    return 0;
  }
  if (monthsDisabled > 12) {
    return 0;
  }
  if (isPartTime) {
    return 0;
  }
  // Compute the disability amount.
  // ...
}
```

#### Solution

Consolidate all these conditionals in a single expression.

```ts
disabilityAmount(): number {
  if (isNotEligibleForDisability()) {
    return 0;
  }
  // Compute the disability amount.
  // ...
}
```

#### Why Refactor

Your code contains many alternating operators that perform identical actions. It
isn't clear why the operators are split up.

The main purpose of consolidation is to extract the conditional to a separate
method for greater clarity.

#### Benefits

- Eliminates duplicate control flow code. Combining multiple conditionals that
have the same "destination" helps to show that you're doing only one complicated
check leading to one action.

- By consolidating all operators, you can now isolate this complex expression in
a new method with a name that explains the conditional's purpose.

#### How to Refactor

Before refactoring, make sure that the conditionals don't have any "side
effects" or otherwise modify something, instead of simply returning values. Side
effects may be hiding in the code executed inside the operator itself, such as
when something is added to a variable based on the results of a conditional.

1. Consolidate the conditionals in a single expression by using `and` and `or`.
As a general rule when consolidating:

    - Nested conditionals are joined using `and`.

    - Consecutive conditionals are joined with `or`.

2. Perform [Extract Method](#extract-method) on the operator conditions and give
the method a name that reflects the expression's purpose.

#### Eliminates smell

- [Duplicate Code](#duplicate-code)

### Consolidate Duplicate Conditional Fragments

#### Problem

Identical code can be found in all branches of a conditional.

```ts
if (isSpecialDeal()) {
  total = price * 0.95;
  send();
} else {
  total = price * 0.98;
  send();
}
```

#### Solution

Move the code outside of the conditional.

```ts
if (isSpecialDeal()) {
  total = price * 0.95;
} else {
  total = price * 0.98;
}
send();
```

#### Why Refactor

Duplicate code is found inside all branches of a conditional, often as the
result of evolution of the code within the conditional branches. Team
development can be a contributing factor to this.

#### Benefits

Code deduplication.

#### How to Refactor

1. If the duplicated code is at the beginning of the conditional branches, move
the code to a place before the conditional.

2. If the code is executed at the end of the branches, place it after the
conditional.

3. If the duplicate code is randomly situated inside the branches, first try to
move the code to the beginning or end of the branch, depending on whether it
changes the result of the subsequent code.

4. If appropriate and the duplicate code is longer than one line, try using
[Extract Method](#extract-method).

#### Eliminates smell

- [Extract Method](#extract-method)

### Remove Control Flag

#### Problem

You have a boolean variable that acts as a control flag for multiple boolean
expressions.

![docs/remove-control-flag/before.png](https://user-images.githubusercontent.com/66368562/116731630-53392100-a9c0-11eb-985e-20aa975d72db.png)

#### Solution

Instead of the variable, use `break`, `continue` and `return`.

![docs/remove-control-flag/after.png](https://user-images.githubusercontent.com/66368562/116731632-53d1b780-a9c0-11eb-9969-ac47ba731eb5.png)

#### Why Refactor

Control flags date back to the days of yore, when "proper" programmers always
had one entry point for their functions (the function declaration line) and one
exit point (at the very end of the function).

In modern programming languages this style tic is obsolete, since we have
special operators for modifying the control flow in loops and other complex
constructions:

- `break`: stops loop

- `continue`: stops execution of the current loop branch and goes to check the
loop conditions in the next iteration

- `return`: stops execution of the entire function and returns its result if
given in the operator

#### Benefits

Control flag code is often much more ponderous than code written with control
flow operators.

#### How to Refactor

1. Find the value assignment to the control flag that causes the exit from the
loop or current iteration.

2. Replace it with `break`, if this is an exit from a loop; `continue`, if this
is an exit from an iteration, or `return`, if you need to return this value from
the function.

3. Remove the remaining code and checks associated with the control flag.

### Replace Nested Conditional with Guard Clauses

#### Problem

You have a group of nested conditionals and it's hard to determine the normal
flow of code execution.

```ts
getPayAmount(): number {
  let result: number;
  if (isDead){
    result = deadAmount();
  } else {
    if (isSeparated){
      result = separatedAmount();
    } else {
      if (isRetired){
        result = retiredAmount();
      } else {
        result = normalPayAmount();
      }
    }
  }
  return result;
}
```

#### Solution

Isolate all special checks and edge cases into separate clauses and place them
before the main checks. Ideally, you should have a "flat" list of conditionals,
one after the other.

```ts
getPayAmount(): number {
  if (isDead){
    return deadAmount();
  }
  if (isSeparated){
    return separatedAmount();
  }
  if (isRetired){
    return retiredAmount();
  }
  return normalPayAmount();
}
```

### Replace Conditional with Polymorphism

#### Problem

You have a conditional that performs various actions depending on object type or
properties.

```ts
class Bird {
  // ...
  getSpeed(): number {
    switch (type) {
      case EUROPEAN:
        return getBaseSpeed();
      case AFRICAN:
        return getBaseSpeed() - getLoadFactor() * numberOfCoconuts;
      case NORWEGIAN_BLUE:
        return (isNailed) ? 0 : getBaseSpeed(voltage);
    }
    throw new Error("Should be unreachable");
  }
}
```

#### Solution

Create subclasses matching the branches of the conditional. In them, create a
shared method and move code from the corresponding branch of the conditional to
it. Then replace the conditional with the relevant method call. The result is
that the proper implementation will be attained via polymorphism depending on
the object class.

```ts
abstract class Bird {
  // ...
  abstract getSpeed(): number;
}

class European extends Bird {
  getSpeed(): number {
    return getBaseSpeed();
  }
}
class African extends Bird {
  getSpeed(): number {
    return getBaseSpeed() - getLoadFactor() * numberOfCoconuts;
  }
}
class NorwegianBlue extends Bird {
  getSpeed(): number {
    return (isNailed) ? 0 : getBaseSpeed(voltage);
  }
}

// Somewhere in client code
let speed = bird.getSpeed();
```

#### Why Refactor

This refactoring technique can help if your code contains operators performing
various tasks that vary based on:

- Class of the object or interface that it implements

- Value of an object's field

- Result of calling one of an object's methods

If a new object property or type appears, you will need to search for and add
code in all similar conditionals. Thus the benefit of this technique is
multiplied if there are multiple conditionals scattered throughout all of an
object's methods.

#### Benefits

- This technique adheres to the *Tell-Don't-Ask* principle: instead of asking an
object about its state and then performing actions based on this, it's much
easier to simply tell the object what it needs to do and let it decide for
itself how to do that.

- Removes duplicate code. You get rid of many almost identical conditionals.

- If you need to add a new execution variant, all you need to do is add a new
subclass without touching the existing code (*Open/Closed Principle*).

#### How to Refactor

##### Preparing to Refactor

For this refactoring technique, you should have a ready hierarchy of classes
that will contain alternative behaviors. If you don't have a hierarchy like
this, create one. Other techniques will help to make this happen:

- **Replace Type Code with Subclasses.** Subclasses will be created for all
values of a particular object property. This approach is simple but less
flexible since you can't create subclasses for the other properties of the
object.

- **Replace Type Code with State/Strategy.** A class will be dedicated for a
particular object property and subclasses will be created from it for each value
of the property. The current class will contain references to the objects of
this type and delegate execution to them.

The following steps assume that you have already created the hierarchy.

##### Refactoring Steps

1. If the conditional is in a method that performs other actions as well,
perform [Extract Method](#extract-method).

2. For each hierarchy subclass, redefine the method that contains the
conditional and copy the code of the corresponding conditional branch to that
location.

3. Delete this branch from the conditional.

4. Repeat replacement until the conditional is empty. Then delete the
conditional and declare the method abstract.

#### Eliminates smell

- [Switch Statements](#switch-statements)

### Introduce Null Object

#### Problem

Since some methods return `null` instead of real objects, you have many checks
for `null` in your code.

```ts
if (customer == null) {
  plan = BillingPlan.basic();
}
else {
  plan = customer.getPlan();
}
```

#### Solution

Instead of `null`, return a null object that exhibits the default behavior.

```ts
class NullCustomer extends Customer {
  isNull(): boolean {
    return true;
  }
  getPlan(): Plan {
    return new NullPlan();
  }
  // Some other NULL functionality.
}

// Replace null values with Null-object.
let customer = (order.customer != null) ? order.customer : new NullCustomer();

// Use Null-object as if it's normal subclass.
plan = customer.getPlan();
```

#### Why Refactor

Dozens of checks for `null` make your code longer and uglier.

#### Drawbacks

The price of getting rid of conditionals is creating yet another new class.

#### How to Refactor

1. From the class in question, create a subclass that will perform the role of
null object.

2. In both classes, create the method `isNull()`, which will return `true` for a
null object and `false` for a real class.

3. Find all places where the code may return `null` instead of a real object.
Change the code so that it returns a null object.

4. Find all places where the variables of the real class are compared with
`null`. Replace these checks with a call for `isNull()`.

5.  - If methods of the original class are run in these conditionals when a
value doesn't equal `null`, redefine these methods in the null class and insert
the code from the `else` part of the condition there. Then you can delete the
entire conditional and differing behavior will be implemented via polymorphism.

    - If things aren't so simple and the methods can't be redefined, see if you
    can simply extract the operators that were supposed to be performed in the
    case of a `null` value to new methods of the null object. Call these methods
    instead of the old code in `else` as the operations by default.

#### Eliminates smell

- [Switch Statements](#switch-statements)
- [Temporary Field](#temporary-field)

### Rename Method

#### Problem

The name of a method doesn't explain what the method does.

#### Solution

Rename the method.

#### Why Refactor

Perhaps a method was poorly named from the very beginning—for example, someone
created the method in a rush and didn't give proper care to naming it well.

Or perhaps the method was well named at first but as its functionality grew, the
method name stopped being a good descriptor.

#### Benefits

Code readability. Try to give the new method a name that reflects what it does.
Something like `createOrder()`, `renderCustomerInfo()`, etc.

#### How to Refactor

1. See whether the method is defined in a superclass or subclass. If so, you
must repeat all steps in these classes too.

2. The next method is important for maintaining the functionality of the program
during the refactoring process. Create a new method with a new name. Copy the
code of the old method to it. Delete all the code in the old method and, instead
of it, insert a call for the new method.

3. Find all references to the old method and replace them with references to the
new one.

4. Delete the old method. If the old method is part of a public interface, don't
perform this step. Instead, mark the old method as deprecated.

#### Eliminates smell

- [Alternative Classes with Different Interfaces <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/alternative-classes-with-different-interfaces)
- [Comments](#comments)

### Add Parameter

#### Problem

A method doesn't have enough data to perform certain actions.

#### Solution

Create a new parameter to pass the necessary data.

#### Why Refactor

You need to make changes to a method and these changes require adding
information or data that was previously not available to the method.

#### Benefits

The choice here is between adding a new parameter and adding a new private field
that contains the data needed by the method. A parameter is preferable when you
need some occasional or frequently changing data for which there's no point in
holding it in an object all of the time. In this case, the refactoring will pay
off. Otherwise, add a private field and fill it with the necessary data before
calling the method.
#### Drawbacks

Adding a new parameter is always easier than removing it, which is why parameter
lists frequently balloon to grotesque sizes. This smell is known as the
[Long Parameter List](#long-parameter-list).

If you need to add a new parameter, sometimes this means that your class doesn't
contain the necessary data or the existing parameters don't contain the
necessary related data. In both cases, the best solution is to consider moving
data to the main class or to other classes whose objects are already accessible
from inside the method.

#### How to Refactor

1. See whether the method is defined in a superclass or subclass. If the method
is present in them, you will need to repeat all the steps in these classes as
well.

2. The following step is critical for keeping your program functional during the
refactoring process. Create a new method by copying the old one and add the
necessary parameter to it. Replace the code for the old method with a call to
the new method. You can plug in any value to the new parameter (such as `null`
for objects or a zero for numbers).

3. Find all references to the old method and replace them with references to the
new method.

4. Delete the old method. Deletion isn't possible if the old method is part of
the public interface. If that's the case, mark the old method as deprecated.

### Remove Parameter

#### Problem

A parameter isn't used in the body of a method.

#### Solution

Remove the unused parameter.

#### Why Refactor

Every parameter in a method call forces the programmer reading it to figure out
what information is found in this parameter. And if a parameter is entirely
unused in the method body, this "noggin scratching" is for naught.

And in any case, additional parameters are extra code that has to be run.

Sometimes we add parameters with an eye to the future, anticipating changes to
the method for which the parameter might be needed. All the same, experience
shows that it's better to add a parameter only when it's genuinely needed.
After all, anticipated changes often remain just that—anticipated.

#### Benefits

A method contains only the parameters that it truly requires.

#### When Not to Use

If the method is implemented in different ways in subclasses or in a superclass,
and your parameter is used in those implementations, leave the parameter as-is.

#### How to Refactor

1. See whether the method is defined in a superclass or subclass. If so, is the
parameter used there? If the parameter is used in one of these implementations,
hold off on this refactoring technique.

2. The next step is important for keeping the program functional during the
refactoring process. Create a new method by copying the old one and delete the
relevant parameter from it. Replace the code of the old method with a call to
the new one.

3. Find all references to the old method and replace them with references to the
new method.

4. Delete the old method. Don't perform this step if the old method is part of
a public interface. In this case, mark the old method as deprecated.

#### Eliminates smell

- [Speculative Generality](#speculative-generality)

### Separate Query from Modifier

#### Problem

Do you have a method that returns a value but also changes something inside an
object?

```ts
getTotalOutstandingAndSetReadyForSummaries() { ... }
```

#### Solution

Split the method into two separate methods. As you would expect, one of them
should return the value and the other one modifies the object.

```ts
getTotalOutstanding() { ... }
setReadyForSummaries() { ... }
```

#### Why Refactor

This factoring technique implements *Command and Query Responsibility
Segregation*. This principle tells us to separate code responsible for getting
data from code that changes something inside an object.

Code for getting data is named a *query*. Code for changing things in the
*visible state* of an object is named a *modifier*. When a *query* and
*modifier* are combined, you don't have a way to get data without making changes
to its condition. In other words, you ask a question and can change the answer
even as it's being received. This problem becomes even more severe when the
person calling the query may not know about the method's "side effects", which
often leads to runtime errors.

But remember that side effects are dangerous only in the case of *modifiers*
that change the **visible** state of an object. These could be, for example,
fields accessible from an object's public interface, entry in a database, in
files, etc. If a *modifier* only caches a complex operation and saves it within
the private field of a class, it can hardly cause any side effects.

#### Benefits

If you have a *query* that doesn't change the state of your program, you can
call it as many times as you like without having to worry about unintended
changes in the result caused by the mere fact of you calling the method.

#### Drawbacks

In some cases it's convenient to get data after performing a command. For
example, when deleting something from a database you want to know how many rows
were deleted.

#### How to Refactor

1. Create a new *query method* to return what the original method did.

2. Change the original method so that it returns only the result of calling the
new *query method*.

3. Replace all references to the original method with a call to the *query
method*. Immediately before this line, place a call to the *modifier method*.
This will save you from side effects in case if the original method was used in
a condition of a conditional operator or loop.

4. Get rid of the value-returning code in the original method, which now has
become a proper *modifier method*.

### Parameterize Method

#### Problem

Multiple methods perform similar actions that are different only in their
internal values, numbers or operations.

```ts
fivePercentRaise() { ... }
tenPercentRaise() { ... }
```

#### Solution

Combine these methods by using a parameter that will pass the necessary special
value.

```ts
raise(percentage) { ... }
```

#### Why Refactor

If you have similar methods, you probably have duplicate code, with all the
consequences that this entails.

What's more, if you need to add yet another version of this functionality, you
will have to create yet another method. Instead, you could simply run the
existing method with a different parameter.

#### Drawbacks

- Sometimes this refactoring technique can be taken too far, resulting in a long
and complicated common method instead of multiple simpler ones.

- Also be careful when moving activation/deactivation of functionality to a
parameter. This can eventually lead to creation of a large conditional operator
that will need to be treated via
[Replace Parameter with Explicit Methods](#replace-parameter-with-explicit-methods).

#### How to Refactor

1. Create a new method with a parameter and move it to the code that's the same
for all classes, by applying [Extract Method](#extract-method). Note that
sometimes only a certain part of methods is actually the same. In this case,
refactoring consists of extracting only the same part to a new method.

2. In the code of the new method, replace the special/differing value with a
parameter.

3. For each old method, find the places where it's called, replacing these calls
with calls to the new method that include a parameter. Then delete the old
method.

#### Eliminates smell

- [Duplicate Code](#duplicate-code)

### Replace Parameter with Explicit Methods

#### Problem

A method is split into parts, each of which is run depending on the value of a
parameter.

```ts
 setValue(name: string, value: number): void {
  if (name.equals("height")) {
    height = value;
    return;
  }
  if (name.equals("width")) {
    width = value;
    return;
  }
}
```

#### Solution

Extract the individual parts of the method into their own methods and call them
instead of the original method.

```ts
setHeight(arg: number): void {
  height = arg;
}
setWidth(arg: number): number {
  width = arg;
}
```

#### Why Refactor

A method containing parameter-dependent variants has grown massive. Non-trivial
code is run in each branch and new variants are added very rarely.

#### Benefits

Improves code readability. It's much easier to understand the purpose of
`startEngine()` than `setValue("engineEnabled", true)`.

#### When Not to Use

Don't replace a parameter with explicit methods if a method is rarely changed
and new variants aren't added inside it.

#### How to Refactor

1. For each variant of the method, create a separate method. Run these methods
based on the value of a parameter in the main method.

2. Find all places where the original method is called. In these places, place a
call for one of the new parameter-dependent variants.

3. When no calls to the original method remain, delete it.

#### Eliminates smell

- [Switch Statements](#switch-statements)
- [Long Method](#long-method)

### Preserve Whole Object

#### Problem

You get several values from an object and then pass them as parameters to a
method.

```ts
let low = daysTempRange.getLow();
let high = daysTempRange.getHigh();
let withinPlan = plan.withinRange(low, high);
```

#### Solution

Instead, try passing the whole object.

```ts
let withinPlan = plan.withinRange(daysTempRange);
```

#### Why Refactor

The problem is that each time before your method is called, the methods of the
future parameter object must be called. If these methods or the quantity of data
obtained for the method are changed, you will need to carefully find a dozen
such places in the program and implement these changes in each of them.

After you apply this refactoring technique, the code for getting all necessary
data will be stored in one place—the method itself.

#### Benefits

- Instead of a hodgepodge of parameters, you see a single object with a
comprehensible name.

- If the method needs more data from an object, you won't need to rewrite all
the places where the method is used—merely inside the method itself.

#### Drawbacks

Sometimes this transformation causes a method to become less flexible:
previously the method could get data from many different sources but now,
because of refactoring, we're limiting its use to only objects with a particular
interface.

#### How to Refactor

1. Create a parameter in the method for the object from which you can get the
necessary values.

2. Now start removing the old parameters from the method one by one, replacing
them with calls to the relevant methods of the parameter object. Test the
program after each replacement of a parameter.

3. Delete the getter code from the parameter object that had preceded the method
call.

#### Eliminates smell

- [Primitive Obsession](#primitive-obsession)
- [Long Parameter List](#long-parameter-list)
- [Long Method](#long-method)
- [Data Clumps <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/data-clumps)

### Replace Parameter with Method Call

#### Problem

Calling a query method and passing its results as the parameters of another
method, while that method could call the query directly.

```ts
let basePrice = quantity * itemPrice;
const seasonDiscount = this.getSeasonalDiscount();
const fees = this.getFees();
const finalPrice = discountedPrice(basePrice, seasonDiscount, fees);
```

#### Solution

Instead of passing the value through a parameter, try placing a query call
inside the method body.

```ts
let basePrice = quantity * itemPrice;
let finalPrice = discountedPrice(basePrice);
```

### Why Refactor

A long list of parameters is hard to understand. In addition, calls to such
methods often resemble a series of cascades, with winding and exhilarating value
calculations that are hard to navigate yet have to be passed to the method. So
if a parameter value can be calculated with the help of a method, do this inside
the method itself and get rid of the parameter.

#### Benefits

We get rid of unneeded parameters and simplify method calls. Such parameters are
often created not for the project as it's now, but with an eye for future needs
that may never come.

#### Drawbacks

You may need the parameter tomorrow for other needs... making you rewrite the
method.

#### How to Refactor

1. Make sure that the value-getting code doesn't use parameters from the current
method, since they'll be unavailable from inside another method. If so, moving
the code isn't possible.

2. If the relevant code is more complicated than a single method or function
call, use [Extract Method](#extract-method) to isolate this code in a new method
and make the call simple.

3. In the code of the main method, replace all references to the parameter being
replaced with calls to the method that gets the value.

4. Use [Remove Parameter](#remove-parameter) to eliminate the now-unused
parameter.

### Introduce Parameter Object

#### Problem

```ts
amountInvocedIn(start: Date, end: Date) { ... }
amountReceivedIn(start: Date, end: Date) { ... }
amountOverdueIn(start: Date, end: Date) { ... }
```

Your methods contain a repeating group of parameters.

#### Solution

```ts
amountInvocedIn(date: DateRange) { ... }
amountReceivedIn(date: DateRange) { ... }
amountOverdueIn(date: DateRange) { ... }
```

Replace these parameters with an object.

#### Why Refactor

Identical groups of parameters are often encountered in multiple methods. This
causes code duplication of both the parameters themselves and of related
operations. By consolidating parameters in a single class, you can also move the
methods for handling this data there as well, freeing the other methods from
this code.

#### Benefits

- More readable code. Instead of a hodgepodge of parameters, you see a single
object with a comprehensible name.

- Identical groups of parameters scattered here and there create their own kind
of code duplication: while identical code isn't being called, identical groups
of parameters and arguments are constantly encountered.

#### Drawbacks

If you move only data to a new class and don't plan to move any behaviors or
related operations there, this begins to smell of a [Data Class](#data-class).

#### How to Refactor

1. Create a new class that will represent your group of parameters. Make the
class immutable.

2. In the method that you want to refactor, use [Add Parameter](#add-parameter),
which is where your parameter object will be passed. In all method calls, pass
the object created from old method parameters to this parameter.

3. Now start deleting old parameters from the method one by one, replacing them
in the code with fields of the parameter object. Test the program after each
parameter replacement.

4. When done, see whether there's any point in moving a part of the method (or
sometimes even the whole method) to a parameter object class. If so, use
[Move Method](#move-method) or [Extract Method](#extract-method).

#### Eliminates smell

- [Long Parameter List](#long-parameter-list)
- [Data Clumps <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/smells/data-clumps)
- [Primitive Obsession](#primitive-obsession)
- [Long Method](#long-method)

### Replace Constructor with Factory Method

#### Problem

```ts
class Employee {
  constructor(type: number) {
    this.type = type;
  }
  // ...
}
```

You have a complex constructor that does something more than just setting
parameter values in object fields.

#### Solution

```ts
class Employee {
  static create(type: number): Employee {
    let employee = new Employee(type);
    // Do some heavy lifting.
    return employee;
  }
  // ...
}
```

Create a factory method and use it to replace constructor calls.

#### Why Refactor

The most obvious reason for using this refactoring technique is related to
[Replace Type Code with Subclasses](#replace-type-code-with-subclasses).

You have code in which a object was previously created and the value of the
coded type was passed to it. After use of the refactoring method, several
subclasses have appeared and from them you need to create objects depending on
the value of the coded type. Changing the original constructor to make it return
subclass objects is impossible, so instead we create a static factory method
that will return objects of the necessary classes, after which it replaces all
calls to the original constructor.

Factory methods can be used in other situations as well, when constructors
aren't up to the task. They can be important when attempting to
[Change Value to Reference <img src="https://user-images.githubusercontent.com/66368562/116732798-9a73e180-a9c1-11eb-8306-6e9ad8bdda3d.png" />](https://refactoring.guru/change-value-to-reference).
They can also be used to set various creation modes that go beyond the number
and types of parameters.

#### Benefits

- A factory method doesn't necessarily return an object of the class in which it
was called. Often these could be its subclasses, selected based on the arguments
given to the method.

- A factory method can have a better name that describes what and how it returns
what it does, for example `Troops::GetCrew(myTank)`.

- A factory method can return an already created object, unlike a constructor,
which always creates a new instance.

#### How to Refactor

1. Create a factory method. Place a call to the current constructor in it.

2. Replace all constructor calls with calls to the factory method.

3. Declare the constructor private.

4. Investigate the constructor code and try to isolate the code not directly
related to constructing an object of the current class, moving such code to the
factory method.

### Replace Error Code with Exception

#### Problem

A method returns a special value that indicates an error?

```ts
withdraw(amount: number): number {
  if (amount > _balance) {
    return -1;
  }
  else {
    balance -= amount;
    return 0;
  }
}
```

#### Solution

Throw an exception instead.

```ts
withdraw(amount: number): void {
  if (amount > _balance) {
    throw new Error();
  }
  balance -= amount;
}
```

#### Why Refactor

Returning error codes is an obsolete holdover from procedural programming. In
modern programming, error handling is performed by special classes, which are
named exceptions. If a problem occurs, you "throw" an error, which is then
"caught" by one of the exception handlers. Special error-handling code, which is
ignored in normal conditions, is activated to respond.

#### Benefits

- Frees code from a large number of conditionals for checking various error
codes. Exception handlers are a much more succinct way to differentiate normal
execution paths from abnormal ones.

- Exception classes can implement their own methods, thus containing part of the
error handling functionality (such as for sending error messages).

- Unlike exceptions, error codes can't be used in a constructor, since a
constructor must return only a new object.

#### Drawbacks

An exception handler can turn into a goto-like crutch. Avoid this! Don't use
exceptions to manage code execution. Exceptions should be thrown only to inform
of an error or critical situation.

#### How to Refactor

Try to perform these refactoring steps for only one error code at a time. This
will make it easier to keep all the important information in your head and avoid
errors.

1. Find all calls to a method that returns error codes and, instead of checking
for an error code, wrap it in `try`/`catch` blocks.

2. Inside the method, instead of returning an error code, throw an exception.

3. Change the method signature so that it contains information about the
exception being thrown (`@throws` section).

### Replace Exception with Test

#### Problem

You throw an exception in a place where a simple test would do the job?

```ts
getValueForPeriod(periodNumber: number): number {
  try {
    return values[periodNumber];
  } catch (ArrayIndexOutOfBoundsException e) {
    return 0;
  }
}
```

#### Solution

Replace the exception with a condition test.

```ts
getValueForPeriod(periodNumber: number): number {
  if (periodNumber >= values.length) {
    return 0;
  }
  return values[periodNumber];
}
```

#### Why Refactor

Exceptions should be used to handle irregular behavior related to an unexpected
error. They shouldn't serve as a replacement for testing. If an exception can be
avoided by simply verifying a condition before running, then do so. Exceptions
should be reserved for real errors.

For instance, you entered a minefield and triggered a mine there, resulting in
an exception; the exception was successfully handled and you were lifted through
the air to safety beyond the mine field. But you could have avoided this all by
simply reading the warning sign in front of the minefield to begin with.

#### Benefits

A simple conditional can sometimes be more obvious than exception handling code.

#### How to Refactor

1. Create a conditional for an edge case and move it before the `try`/`catch`
block.

2. Move code from the `catch` section inside this conditional.

3. In the `catch` section, place the code for throwing a usual unnamed exception
and run all the tests.

4. If no exceptions were thrown during the tests, get rid of the `try`/`catch`
operator.
