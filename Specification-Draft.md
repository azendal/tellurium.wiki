## Background

System always have failures, and as wise men say, all will eventually fail. As system get bigger and complex it gets harder to determine if the system has a problem and every time that a change is introduced, it gets very hard to test all system components because we are not fully aware of its interactions.

One solution is to test the system, but testing takes time and requires careful precision and order, timing and execution of testing involving people is prone to errors and is a huge impact on costs. Automated testing is a very good solution to the problem but often is not done properly and a new set of dependencies is introduced.

On new environments where multi-threading and asynchronous operations is a common thing. We don't (or did not) have good ways to test code that use this features.

## Hypothesis

Going back to the basics of testing and creating a new framework that enforces the best practices of this discipline should improve the current state of testing.

## Solution proposal

A new testing framework based on the book "X Unit Test Patterns" should be a good foundation because it would save us from creating a new semantics on the testing and we would have a good set of documentation for the solution.

## Functional Specification

### Te

Main namespace for the code classes and methods.

### Te.Suite

Is the way to group tests regarding the same subject.

### Te.Description

The group of tests regarding one aspect of the system described on the suite.

### Te.Specification

The specification of the system behavior.

### Te.Reporter

The way the framework informs about the results of the executed tests.

### Features of a test

Every test is independent from the rest of the system and even from the other tests.

- Asynchronous
- setup its own objects
- only read data
- any change must
  - setup its own data
  - data must be unique
  - data must not read from other specs
- assertions
- clean all data
- notify completion

Tellurium will automatically report once all of the test are completed using the configured reporter.

### Structuring a test.

```
Te.Suite (Tested system)
  Te.Description (system aspect)
    Te.Specification (expectation)
    ...
    Te.Specification
  ...
  Te.Description
    Te.Specification
    ...
    Te.Specification
```

### Code Organization

```
Tellurium
  Assertion
  Context
  Description
  Executable
  Reporter
   Console
   Firebug
  Specification
  Spy
  SpyFactory
  Stub
  StubFactory
  Suite
```

### Execution sequence

```
         
[suite] -> [description] -> [specification] ->\
                         -> [specification]   |
 /--------------------------------------------/
 --> [Report]
```

As you can see specifications started running at the same time. This means that conceptually are running at the same time, or not, but that is not the point the point is that they run in async mode. All specifications get dispatched at the same time so the code is considering all the nuances this creates.

```
v Execution    [suite]
^ Notification  |- [description]
                    |- [specification]
                    \- [specification]
                \- [description]
```

Every level must be completed to consider that the parent is completed and reporter will only trigger once the entire suite is completed. But there are other tools on the framework that require variations of the execution flow. (Setup, Teardown), (BeforeEach, afterEach)

```
v Execution    [suite]
^ Notification  |- [description]
                    \- [beforeEach]
                    \- [description]
                        |- [beforeEach]
                        |- [specification]
                        \- [specification]
```

## Technical Specification

Allmost all api methods on Tellurium create a fluent api that rely on
currying functions to accomplish flow execution patterns.

### Tellurium.suite(description):Function

1. let factory to be a new function(code:Function):Suite
  1. let suite to be a new Tellurium.Suite with description and code
  1. set suite.parent to Tellurium
  1. call Tellurium.children.push with suite
  1. return suite
1. return suite


### Tellurium.run(ids):Tellurium

1. set this completedChildren to be an empty array
1. for every child on children
  1. call child.run


### Tellurium.childCompleted(child)

1. call this completedChildren push with child
1. if completedChildren length equals children
  1. report


### Tellurium.completed

1. set this.isCompleted to true

For all the new guys around here, you will see the promise pattern around here, it was not famous when this thing was created, but the implementation works, so probably time to change this to a more sophisticated construct.