# Context

Create execution context for Tellurium.Suite and Tellurium.Description

## Background

Tellurium has several execution contexts Suite, Description and Specification and Suite is basically a Description with some minor changes, so there are many ways to code this and provide the functionality that we need.

## Problem

Provide an mixin execution functionality for several objects.

## Hypothesis

Create a Neon Module that provides the utilities and factory methods to create a execution namespace that can be included into Tellurium.Suite and Tellurium.Description.

## Black Box

```
[Te.{Class}] << Te.Context
```

## Theory of Operation

Context will provide everything that a context should need. On Tellurium we have

- Suite
  - Description
    - Description
      - Specification
      - Specification
      - Specification
  - Description
    - Specification
    - Specification
    - Specification

So it will provide factory methods for specifications, descriptions and setups and tear-downs for either contexts and specifications. According to testing patterns when something is required before the execution starts its called a setup and its closed on tear-down. for every test it is called a before-each and after-each. With this utilities we can isolate the tests properly and as a consequence every test needs a space to have its own data which we call a registry so this is a utility that Context must provide too.

There is one last thing to note here, contexts can have other contexts so it behaves like a tree and as such, we need to provide node-like functionality.

## Functional Specification

### init

- description: a string to describe what is the context about
- code: a function that holds the execution code for the context

Initializes the object properties

### appendChild

- child: a context of any kind, could be description or specification

provides a way to add a child

### setParent

- parent: a Suite or a description

Sets who is the node holding this one and also serves to notify about updates

### setup

- code: a function reference

its a method allocation function to store a function that will be executed once before execution starts. Also serves as a factory for Executable objects

### tearDown

- code: a function reference

its a method allocation function to store a function that will be executed after all children executions completed. Also servers as a factory for Executable objects

### describe

- description: a string that describes the child description

Generally is to give more specialization to a group of tests. This method serves as a Description factory and returns a function that when executed completes the partial application of the Description arguments.

### specify

- description: a string that describes the specification

This is the actual test container, so this method serves as a factory for a Specification object that returns a function that receives the code that applies the partial arguments to the Specification.

### beforeEach

- code: a reference to a function with the code to run

### afterEach

- code: a reference to a function with the code to run

### run

Run the context code

### runBeforeEach



### runAfterEach
### childCompleted
### completed