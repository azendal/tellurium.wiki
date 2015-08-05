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
### appendChild
### setParent
### setup
### tearDown
### describe
### specify
### beforeEach
### afterEach
### run
### runBeforeEach
### runAfterEach
### childCompleted
### completed